# Thiết kế hệ thống: Chatbot phân tích bán hàng & Dashboard trên Azure

> Nguồn yêu cầu: [`requirement.md`](../requirement.md). Tài liệu đi theo quy trình 4 bước: (1) yêu cầu & ước lượng → (2) kiến trúc tổng thể → (3) đi sâu các thành phần khó → (4) trade-off & cải tiến.

## 0. Tóm tắt các quyết định chính

| # | Quyết định | Lý do ngắn |
|---|---|---|
| D1 | **LLM không bao giờ viết SQL và không bao giờ thấy dữ liệu kinh doanh.** LLM chỉ dịch câu hỏi (đã làm sạch) thành *Query Intent* JSON dựa trên **metadata** của semantic layer. Ứng dụng tự biên dịch intent → SQL, chạy truy vấn rồi hiển thị dashboard ngay cho yêu cầu biểu đồ hoặc trả lời bằng template cho câu hỏi dữ liệu. | Đáp ứng ràng buộc "dữ liệu nhạy cảm tuyệt đối không tới LLM" bằng kiến trúc, không chỉ bằng bộ lọc. Đồng thời chặn prompt-injection sinh SQL tùy ý. |
| D2 | **Mọi lời gọi mô hình đi qua một cổng duy nhất: LLM Gateway + Sensitivity Guard**, deny-by-default. Chỉ managed identity của Gateway có quyền gọi Azure OpenAI (tắt key auth). | Một điểm kiểm soát duy nhất, kiểm chứng được, ghi kiểm toán được. |
| D3 | **Semantic layer có version** (metric/dimension/phân loại/quan hệ khai báo bằng YAML trong git). | Trường & chỉ số sẽ thay đổi; một nguồn định nghĩa cho cả chatbot, dashboard và bộ câu hỏi chuẩn. |
| D4 | **Dashboard tạo từ chat hiển thị ngay và được lưu theo yêu cầu của người dùng.** Bản lưu chỉ chứa *định nghĩa* (intent và chart spec). Mỗi lần mở lại, tile được tính theo **quyền hiện tại của người xem**. | "Dashboard, biểu đồ, câu trả lời luôn áp dụng quyền hiện tại của người xem". |
| D5 | **Cache kết quả theo `(query, scope quyền, data_version)`**, kiểm tra quyền *trước* khi đọc cache; prewarm sau mỗi lần kho cập nhật. | Giảm truy vấn lặp để đạt mục tiêu p95 8s khi mở lại và 15s khi hỏi, đồng thời đáp ứng yêu cầu về quyền và độ mới. |
| D6 | **Quyền được tính phía server mỗi request** từ cache entitlement TTL ngắn, đồng bộ từ Entra ID (Graph change notifications + delta poll). Không tin claim trong token cho phạm vi vùng. | Thu hồi quyền có hiệu lực ≤ 5 phút dù access token Entra sống 60–90 phút. |
| D7 | **Một region, zone-redundant** cho mọi thành phần; DR bằng IaC + PITR. | 99,5%/tháng và RTO 2h/RPO 24h không cần active-active đa region. |

---

## 1. Bước 1 — Yêu cầu, giả định, ước lượng

### 1.1 Yêu cầu chức năng

| ID | Yêu cầu |
|---|---|
| F1 | Hỏi bằng tiếng Anh; hỏi tiếp dựa trên ngữ cảnh câu trước (lọc lại, thêm chỉ số, đổi chiều phân tích). |
| F2 | Câu trả lời cần biểu đồ → tạo và hiển thị dashboard trực tiếp. Câu hỏi tra cứu hoặc giải thích số liệu → trả văn bản. Cả hai kèm **định nghĩa chỉ số, bộ lọc đã áp dụng, thời điểm dữ liệu (as-of)**. |
| F3 | Câu hỏi đa nghĩa → đưa lựa chọn. Thiếu dữ liệu → báo rõ thiếu gì. |
| F4 | Lưu dashboard vừa tạo để mở lại và chia sẻ trong tổ chức. |
| F5 | Ban điều hành xem mọi vùng; quản lý vùng chỉ xem vùng mình phụ trách; luôn theo quyền hiện tại của người xem. |
| F6 | Đăng nhập Microsoft Entra ID. |

### 1.2 Yêu cầu phi chức năng (đo được)

| ID | Hạng mục | Tiêu chí nghiệm thu |
|---|---|---|
| N1 | Dữ liệu tới LLM | 0 nội dung nhạy cảm/chưa phân loại tới LLM: câu hỏi, lịch sử, ví dụ dữ liệu, kết quả truy vấn, nội dung tool. Số liệu tổng hợp cũng phải qua phân loại. |
| N2 | Bảo mật | Read-only với kho; kiểm tra quyền phía server; xử lý trong mạng riêng; mã hóa in-transit & at-rest; không dùng dữ liệu để huấn luyện. |
| N3 | Tải | 40 người gửi câu hỏi cùng lúc, gồm 20 yêu cầu tạo dashboard và 20 câu hỏi trả văn bản. |
| N4 | Tốc độ | Đo riêng p95 từ lúc gửi đến lúc dashboard mới hiển thị đủ biểu đồ hoặc câu trả lời văn bản hiển thị đầy đủ, mỗi nhóm ≤ 15s dưới tải N3. p95 mở lại dashboard đã lưu đủ 6 biểu đồ ≤ 8s. |
| N5 | Thu hồi quyền | ≤ 5 phút, kể cả dashboard đã chia sẻ và cache. |
| N6 | Kiểm toán | Lưu 90 ngày: ai, khi nào, phạm vi, quyết định; không ghi dữ liệu kinh doanh thô. |
| N7 | Độ mới | Dashboard phản ánh dữ liệu mới ≤ 15 phút sau khi kho cập nhật (kho cập nhật mỗi giờ). |
| N8 | Độ đúng | Bộ câu hỏi chuẩn khớp báo cáo đối chiếu về giá trị, kỳ báo cáo, phạm vi. |
| N9 | Sẵn sàng | 99,5%/tháng (≈ 3h39m downtime/tháng). |
| N10 | Phục hồi | Sự cố phạm vi ứng dụng: RTO 2h; RPO 24h cho dashboard đã lưu. |

### 1.3 Giả định (cần khách hàng xác nhận)

| # | Giả định | Ảnh hưởng nếu sai |
|---|---|---|
| A1 | Kho dữ liệu nằm trên Azure (Fabric Warehouse / Synapse / Databricks SQL) và có thể truy cập qua Private Endpoint. | Nếu on-prem: cần ExpressRoute/VPN, thêm độ trễ. |
| A2 | Tổng người dùng ~1.000; số vùng ~10–20; ~10–15 tổ hợp phạm vi quyền khác nhau. | Số scope lớn → tỷ lệ cache hit giảm, cần năng lực prewarm lớn hơn. |
| A3 | Pipeline nạp kho ghi một **watermark** (bảng `etl_load_log` hoặc sự kiện) khi hoàn tất mỗi lần cập nhật. | Nếu không có: phải dò `MAX(updated_at)` → chậm và kém tin cậy. |
| A4 | Đội dữ liệu có thể tạo **bảng/view tổng hợp** (ví dụ theo ngày × vùng × sản phẩm × kênh) trong kho. Ứng dụng vẫn chỉ đọc. | Nếu không: cần serving store riêng của ứng dụng (xem §6). |
| A5 | Phân quyền vùng được quản lý bằng **nhóm Entra ID** (vd. `SG-Sales-Exec`, `SG-Sales-Region-USCentral`). | Nếu nằm ở hệ thống khác: thêm connector đồng bộ, giữ nguyên cơ chế cache TTL. |
| A6 | Quy tắc phân loại dữ liệu ở mức cột/chỉ số đã có (có thể từ Microsoft Purview). | Chưa có → không column nào được LLM-safe (deny-by-default), chatbot vẫn chạy nhưng ít ngữ cảnh. |
| A7 | Mỗi yêu cầu tạo dashboard trong đợt 40 người sinh một biểu đồ từ một truy vấn; mỗi câu hỏi văn bản dùng một truy vấn. | Nếu một yêu cầu cần nhiều truy vấn, số lượt truy cập kho tăng theo tổng số truy vấn của cả đợt. Đo lại p95 với số biểu đồ thực tế. |

### 1.4 Ước lượng (back-of-the-envelope)

**Đợt gửi câu hỏi đồng thời (N3)**
- **40 yêu cầu đồng thời** vào Chat Orchestrator. Với A7, 20 dashboard × 1 truy vấn + 20 câu văn bản × 1 truy vấn = **40 lượt tra cache kết quả**. Cache lạnh và 40 khóa khác nhau → tối đa 40 truy vấn kho trước khi tính các lượt thử lại. Với giới hạn 32 truy vấn đang chạy, ít nhất 8 lượt phải chờ nếu cả 40 đến kho cùng lúc.
- Một lời gọi sinh intent mỗi câu → tối đa 40 lời gọi LLM chính trong đợt. Prompt ~5K token + output ~0,5K token → **220K token/đợt**. Nếu có một đợt trong một phút, ước lượng **220K TPM và 40 request/phút** trước retry. Mức dự phòng 2× tương ứng khoảng **440K TPM và 80 request/phút**. Cần đo cả các lượt gọi dồn cùng lúc, thời gian chờ và tỷ lệ 429.
- QPS trung bình phụ thuộc tần suất gửi. Ví dụ một đợt mỗi phút tương đương ~0,67 câu/giây tính trung bình trên cả phút. Khi kiểm thử N3, cả 40 câu vẫn được gửi cùng lúc.

**Mở lại dashboard đã lưu**
- ~30 dashboard phổ biến × 6 tile × ~15 scope ≈ **2.700 khóa** có thể prewarm. Tỷ lệ cache hit ≥ 90% là giả định cho dashboard phổ biến đã lưu. Dashboard mới có thể truy vấn các khóa khác.
- Tile từ cache ước tính ~20–50 ms. Tile cold trên bảng tổng hợp ước tính ~0,5–3s trước thời gian xếp hàng. Sáu tile chạy song song, thời gian mở lại phụ thuộc tile hiển thị cuối cùng.

**Lưu trữ của ứng dụng** (kho 100M giao dịch là của khách hàng, không sao chép)

| Dữ liệu | Công thức | Ước lượng |
|---|---|---|
| Dashboard & tile | 1.000 user × 20 dashboard × 6 tile × 2 KB | ~240 MB |
| Trạng thái hội thoại (intent, không có kết quả) | 1.000 × 20 câu/ngày × 4 KB × 90 ngày | ~7 GB |
| Nhật ký kiểm toán | ~70K sự kiện/ngày × 1 KB × 90 ngày | ~6–7 GB |
| Result cache (Redis) | ~10K khóa × ~50 KB | < 1 GB → Redis 3–6 GB |

**Kết luận ước lượng:** với đợt 40 yêu cầu, hai nút thắt cần đo là **(1) truy vấn trên kho 100M dòng** và **(2) độ trễ LLM**. Không cần sharding; cần cache + bảng tổng hợp + giới hạn đồng thời + LLM throughput ổn định.

---

## 2. Bước 2 — Kiến trúc tổng thể

### 2.1 Nguyên tắc

1. **Tách mặt phẳng dữ liệu khỏi mặt phẳng LLM.** LLM làm việc trên *metadata đã phân loại an toàn*; dữ liệu đi đường riêng từ kho → Query Service → trình duyệt.
2. **Deny-by-default** ở cả hai chỗ: quyền xem dữ liệu và quyền gửi nội dung tới LLM.
3. **Quyền của người xem, tại thời điểm xem.** Không lưu dữ liệu đã render; không tin quyền của người tạo dashboard.
4. **Cấu hình thay vì code** cho metric/trường (semantic layer có version).

### 2.2 Sơ đồ

> 📐 Sơ đồ kiến trúc: **[diagrams/architecture-overview.md](diagrams/architecture-overview.md)** — người dùng → Front Door → Container Apps trong VNet → Azure OpenAI / Redis / SQL / Service Bus / kho dữ liệu.

### 2.3 Dịch vụ Azure được chọn và lý do

| Nhu cầu | Dịch vụ | Lý do chọn | Phương án đã cân nhắc |
|---|---|---|---|
| Đăng nhập | **Microsoft Entra ID** (app registration, app roles, security groups) | Yêu cầu bắt buộc; SSO, MFA, Conditional Access. | — |
| Ingress | **Azure Front Door Premium + WAF** với **Private Link origin** | Chỉ một điểm vào public, WAF, TLS; backend không có IP public. | Application Gateway WAF v2 (dùng nếu chỉ truy cập nội bộ qua VPN/ExpressRoute). |
| Compute | **Azure Container Apps** (môi trường *internal*, workload profiles, zone-redundant) | Microservice nhẹ, autoscale KEDA theo HTTP/queue, revisions cho blue-green/canary, ít vận hành hơn AKS. | AKS (thêm chi phí vận hành cho tải hiện tại); App Service (khó tách nhiều worker). |
| LLM | **Azure OpenAI trong Azure AI Foundry**, model GPT-4.1-class (hoặc model GA mới nhất tại thời điểm triển khai), structured outputs, private endpoint, `disableLocalAuth` | Chạy trên Azure; dữ liệu không dùng huấn luyện; hỗ trợ JSON schema output cho intent. Xin **modified abuse monitoring** để prompt không bị lưu 30 ngày. | Copilot trong Power BI / Fabric (gửi dữ liệu kết quả vào LLM → vi phạm N1). |
| Phát hiện dữ liệu nhạy cảm | **Microsoft Presidio** (hoặc container Azure AI Language PII) chạy **trong VNet**, + từ điển giá trị & quy tắc phân loại của khách hàng | Phát hiện ngay trong mạng riêng, không gửi câu hỏi thô ra dịch vụ ngoài. | Gọi Azure AI Language PII SaaS (câu hỏi thô rời khỏi ranh giới ứng dụng). |
| Nhãn phân loại | **Microsoft Purview** (nếu KH dùng) → import vào semantic layer | Một nguồn nhãn cho cột; semantic layer bổ sung nhãn cho metric/tổ hợp. | Khai báo tay trong YAML (vẫn hỗ trợ, là fallback). |
| Metadata ứng dụng | **Azure SQL Database** (General Purpose, zone-redundant, TDE, PITR 35 ngày) | Quan hệ: dashboard–tile–share–ACL; transaction; backup tự động đáp ứng RPO. | Cosmos DB (không cần scale ngang, ACL/join phù hợp SQL hơn). |
| Cache | **Azure Managed Redis** (zone-redundant, private endpoint, Entra auth) | Result cache, entitlement cache, single-flight lock. | Azure Cache for Redis (đang trong lộ trình ngừng). |
| Hàng đợi | **Azure Service Bus Premium** (private endpoint) | Job prewarm, xuất audit, xử lý sự kiện quyền; retry/dead-letter. | Storage Queue (rẻ hơn, đủ dùng nếu cần tiết kiệm). |
| Bí mật | **Key Vault** + **Managed Identity** | Không có secret trong code; khóa CMK nếu KH yêu cầu. | — |
| Quan sát & kiểm toán | **Application Insights** (OpenTelemetry) + **Log Analytics** (bảng audit tùy biến, retention 90 ngày) + export **Blob immutable** | Một chỗ truy vấn KQL; retention theo bảng; WORM cho bằng chứng kiểm toán. | — |
| Kiểm thử tải | **Azure Load Testing** | Gửi đồng thời 20 yêu cầu tạo dashboard và 20 câu hỏi văn bản. Đo p95 riêng theo §5.5. | — |
| IaC/CI-CD | Bicep hoặc Terraform + GitHub Actions/Azure DevOps | Dựng lại toàn bộ môi trường trong < 1h (phục vụ RTO). | — |

### 2.4 API chính (BFF)

```
POST /api/chat/{conversationId}/messages      { text }                 -> stream (SSE) với status, clarification, result
POST /api/chat/{conversationId}/clarify       { choiceId }             -> result
GET  /api/dashboards/{id}                                               -> definition + ACL check
POST /api/dashboards                          { title, tiles[] }        -> id
POST /api/dashboards/{id}/tiles               { intent, chartSpec }     -> tileId
POST /api/dashboards/{id}/render              { tileIds[] }             -> stream (SSE) từng tile
PUT  /api/dashboards/{id}/shares              { principals[], role }
GET  /api/catalog/metrics                                               -> định nghĩa chỉ số (đã lọc theo quyền)
```

Chat trả `result.kind = "text"` với nội dung văn bản, hoặc `result.kind = "dashboard"` với danh sách tile chứa chart spec và dữ liệu để trình duyệt hiển thị ngay. Dashboard từ chat chỉ có ID lưu trữ sau khi người dùng chọn **Lưu** và gọi `POST /api/dashboards` với định nghĩa dashboard.

Mỗi kết quả trả về có khối `meta` (cho từng tile nếu là dashboard):

```json
{
  "metrics": [{ "id": "net_revenue", "definition": "Gross revenue − returns − discounts, excl. tax", "version": "2026.11.1" }],
  "filters": [{ "dim": "region", "values": ["US Central"] }, { "time": "2026-Q2..2026-Q3", "grain": "month" }],
  "permissionScope": { "regions": ["US Central", "US East"], "note": "Đã giới hạn theo quyền của bạn" },
  "dataAsOf": "2026-11-22T09:00:00Z",
  "semanticModelVersion": "2026.11.1"
}
```

### 2.5 Mô hình dữ liệu ứng dụng (Azure SQL)

```
dashboard(id, owner_oid, title, semantic_version, created_at, updated_at, row_version)
tile(id, dashboard_id, position, intent_json, chart_spec_json, semantic_version)
share(dashboard_id, principal_id, principal_type[user|group], role[viewer|editor], granted_by, granted_at)
conversation(id, owner_oid, created_at)
turn(id, conversation_id, seq, sanitized_question, intent_json, status, created_at)   -- không lưu kết quả dữ liệu
semantic_model(version, yaml_blob_ref, published_at, published_by)
golden_question(id, question, expected_intent_json, expected_value_ref, scope)
```

---

## 3. Bước 3 — Đi sâu các thành phần quan trọng

### 3.1 Ranh giới dữ liệu với LLM (N1) — thành phần rủi ro nhất

#### 3.1.1 LLM thấy gì và không thấy gì

| Nội dung | Gửi tới LLM? | Cách xử lý |
|---|---|---|
| System prompt, schema của Query Intent | Có | Tĩnh, đã review. |
| Catalog metric/dimension (tên, mô tả, đồng nghĩa, quan hệ) | Chỉ mục có nhãn `llm_safe=true` | Lấy từ semantic layer; mục chưa có nhãn → bị loại. |
| Giá trị dimension (vd. "US Central") | Chỉ khi giá trị thuộc **allowlist** an toàn; ngược lại thay bằng placeholder `<V1>` | Ánh xạ placeholder ↔ giá trị thật giữ **trong ứng dụng**. |
| Câu hỏi người dùng | Bản **đã làm sạch** | Guard thay các span nhạy cảm/không xác định bằng placeholder. |
| Lịch sử hội thoại | Chỉ câu hỏi đã làm sạch + **intent JSON** của lượt trước | Không bao giờ gửi kết quả lượt trước. |
| Ví dụ few-shot | Câu hỏi + intent mẫu viết tay, không có số liệu thật | Review như code. |
| Kết quả truy vấn | **Không** | Ứng dụng dùng kết quả để điền template văn bản hoặc vẽ dashboard. |
| Kết quả tool (lỗi validate, "metric không tồn tại"...) | Có, sau khi qua Guard | Chỉ chứa ID/metadata, không chứa giá trị dữ liệu. |

#### 3.1.2 Sensitivity Guard (deny-by-default)

Mọi nội dung đi tới LLM phải được đóng gói thành `SafeContent` — **kiểu dữ liệu chỉ Guard tạo được**; LLM Gateway từ chối mọi payload có phần tử không mang nhãn `LLM_SAFE` (kiểm tra lần hai tại Gateway, không chỉ tin Orchestrator).

Xử lý câu hỏi theo span:

1. **Chuẩn hóa & tách span** (token, cụm danh từ, số, email, ID…).
2. **Phân loại từng span**:
   - Từ vựng tiếng Anh thông thường, thuật ngữ trong catalog `llm_safe` → **SAFE**.
   - Khớp giá trị dimension trong allowlist an toàn (vd. tên vùng, kênh) → **SAFE** (hoặc placeholder nếu cấu hình yêu cầu).
   - Khớp giá trị của cột nhạy cảm (tên khách hàng, mã hợp đồng…) qua từ điển/bloom filter cập nhật từ kho → **SENSITIVE → placeholder `<CUSTOMER_1>`**, ánh xạ giữ local.
   - Presidio/recognizer phát hiện PII (email, số điện thoại, số thẻ, tên người…) → **SENSITIVE → placeholder**.
   - Không xếp được (danh từ riêng lạ, chuỗi số dài, mã không rõ) → **UNKNOWN → chặn**, thay bằng `<UNKNOWN_n>`.
3. Nếu span bị chặn là thông tin cần thiết (vd. LLM trả intent có `<UNKNOWN_1>` trong filter), ứng dụng **hỏi lại người dùng bằng UI cục bộ** (chọn giá trị từ danh sách được phép), không gửi giá trị đó cho LLM.
4. Ghi quyết định Guard vào audit: số span theo loại, rule id, hash nội dung — **không ghi nội dung**.

> Ví dụ: "What was net revenue for **Acme Corp** in **US Central** last month?" → LLM nhận: "What was net revenue for `<CUSTOMER_1>` in US Central last month?" → intent `filters: [{dim: customer, values: ["<CUSTOMER_1>"]}, ...]` → Query Service thay `<CUSTOMER_1>` bằng `customer_id` thật khi biên dịch SQL (và vẫn kiểm tra quyền người xem với khách hàng đó).

#### 3.1.3 Phân loại số liệu tổng hợp

Mỗi kết quả (kể cả tổng hợp) có nhãn = **max** nhãn của metric, dimension và filter tham gia, sau đó áp quy tắc hạ nhãn khai báo trong semantic layer, ví dụ:
- `net_revenue` theo `region × month`: Internal → được phép hiển thị theo quyền người xem.
- Bất kỳ metric nào theo `customer`: Confidential — không bao giờ tới LLM.
- Nhóm có số giao dịch/khách hàng < k (vd. k = 10): giữ nhãn gốc (chống suy ngược).
- Không tính được nhãn (thiếu nhãn cột, metric mới chưa phân loại) → **coi là Restricted**.

#### 3.1.4 Diễn giải kết quả

Ứng dụng dùng kết quả truy vấn để điền template cho câu trả lời văn bản, ví dụ “Net revenue in US Central was $X in Oct 2026, down 3.2% from Sep 2026.” Với dashboard, trình duyệt vẽ biểu đồ từ dữ liệu và chart spec do ứng dụng tạo.

#### 3.1.5 Cam kết nền tảng

- Azure OpenAI: dữ liệu prompt/completion không dùng huấn luyện; không fine-tune bằng dữ liệu khách hàng; đăng ký **modified abuse monitoring** (không lưu prompt); private endpoint; tắt public network access và key auth; chỉ managed identity của LLM Gateway có role `Cognitive Services OpenAI User`.
- Không bật logging prompt/response ở bất kỳ tầng nào (App Insights chỉ ghi metric: token, latency, mã lỗi).

### 3.2 Luồng câu hỏi, hỏi tiếp, đa nghĩa, thiếu dữ liệu (F1–F3, N4)

> 📐 Sequence diagram: **[diagrams/chat-question-flow.md](diagrams/chat-question-flow.md)** — Browser → BFF → Orchestrator → Guard → LLM → validate → Query Service → dashboard hoặc văn bản.

**Query Intent** (đầu ra duy nhất được phép của LLM, kiểm bằng JSON Schema):

```json
{
  "type": "query",
  "metrics": ["net_revenue"],
  "dimensions": ["region", "month"],
  "filters": [],
  "time": { "relative": "last_n_quarters", "n": 2, "complete_periods_only": true, "grain": "month" },
  "response_kind": "dashboard",
  "chart_hint": "line"
}
```

**Hỏi tiếp:** lượt 2 "Only keep US central and add return rate" → LLM nhận intent lượt 1 + câu mới, trả **patch**:

```json
{ "type": "patch", "ops": [
  { "op": "add", "path": "/filters/-", "value": { "dim": "region", "op": "in", "values": ["US Central"] } },
  { "op": "add", "path": "/metrics/-", "value": "return_rate" } ] }
```

Ứng dụng áp patch → intent mới → validate → chạy. Lượt hỏi tiếp giữ `response_kind` của lượt trước nếu người dùng chỉ đổi chỉ số hoặc bộ lọc. Yêu cầu rõ như “Give me the numbers in text” cập nhật dạng kết quả qua patch. Trạng thái hội thoại lưu intent có cấu trúc để hỏi tiếp.

**Đa nghĩa (F3):** phát hiện bằng **hai lớp**:
1. Tất định: thuật ngữ khớp > 1 metric trong catalog (vd. "revenue" → `gross_revenue` | `net_revenue`), hoặc kỳ thời gian mơ hồ ("last two quarters": đã đóng sổ hay gồm quý hiện tại?) → trả `clarification` với các lựa chọn **lấy từ catalog**, kèm định nghĩa.
2. LLM có thể trả `{"type":"clarification","options":[...]}`; option ID phải tồn tại trong catalog, nếu không → loại.

**Thiếu dữ liệu (F3):** validator kiểm tra và trả thông báo cụ thể:
- metric/dimension không có trong semantic model ("Chưa có chỉ số *customer lifetime value*");
- không có đường join giữa metric và dimension ("*return_rate* không phân tích được theo *sales rep*");
- khoảng thời gian ngoài coverage (bảng coverage min/max date theo fact) ("Dữ liệu hoàn hàng chỉ có từ 2025-01");
- vùng ngoài quyền ("Bạn không có quyền xem vùng EU West" — tách bạch với "không có dữ liệu");
- kết quả rỗng hợp lệ ("Không có giao dịch thỏa bộ lọc").

**Chọn dạng trả lời:** ứng dụng kiểm tra `response_kind` theo intent và yêu cầu của người dùng. “Plot monthly net revenue by region” → `dashboard`. “What was net revenue in US Central last month?” → `text`. Một câu hỏi số liệu vẫn có thể trả văn bản khi truy vấn có chiều thời gian.

**Chọn biểu đồ:** với kết quả `dashboard`, ứng dụng tạo chart spec theo dạng dữ liệu (ví dụ chiều thời gian → line, nhóm phân loại ít giá trị → bar). Ứng dụng kiểm tra `chart_hint` trước khi dùng.

**Câu hỏi đã kiểm chứng (verified queries):** câu hỏi khớp (embedding similarity, ngưỡng cao) với câu hỏi chuẩn và cùng dạng kết quả → dùng intent đã kiểm chứng, bỏ qua LLM → nhanh hơn và đúng như báo cáo đối chiếu.

**Ngân sách độ trễ ước tính cho cả hai dạng câu hỏi (p95 ≤ 15s mỗi nhóm):**

| Bước | p95 mục tiêu |
|---|---|
| Entitlement + catalog (cache) | 0,1s |
| Guard | 0,3s |
| LLM sinh intent (structured output, ~0,5K token ra) | 5s |
| Validate + compile | 0,1s |
| Truy vấn (cache hit / bảng tổng hợp cold) | 0,05s / 4s |
| Template văn bản hoặc tạo chart spec và render dashboard | 0,2s |
| **Cộng ngân sách các bước** | **~10s** trước thời gian xếp hàng và retry |

Dùng **PTU (provisioned)** hoặc Data Zone Standard. Sizing ban đầu theo §1.4, sau đó đo p95 end-to-end, thời gian chờ và 429 dưới tải N3. Gateway theo dõi độ trễ và fallback sang deployment thứ hai cùng geography trong ngân sách còn lại.

### 3.3 Semantic layer & thay đổi trường/chỉ số

- Định nghĩa trong YAML (git) → CI kiểm tra với `INFORMATION_SCHEMA` của kho (cột tồn tại, kiểu dữ liệu, join key) → publish thành version bất biến (`2026.11.1`).
- Mỗi metric: `id`, `label`, `synonyms`, `definition` (văn bản hiển thị cho người dùng), `sql_expression`, `grain`, `allowed_dimensions`, `classification`, `llm_safe`, `aggregate_rules`, `owner`, `status: active|deprecated`, `replaced_by`.
- **Aggregate-aware routing:** compiler chọn bảng tổng hợp nhỏ nhất thỏa grain/dimension của intent, fallback về bảng fact.
- **Tương thích ngược:** tile lưu `metric_id` + `semantic_version`. Đổi tên → alias; xóa → `deprecated` + `replaced_by`; tile tham chiếu metric không còn → hiển thị "Chỉ số đã ngừng, đề xuất thay bằng …" thay vì lỗi.
- **Drift detection:** job hằng giờ so semantic model với schema kho; lệch → cảnh báo, metric liên quan tạm `unavailable` (fail-closed).

### 3.4 Phân quyền, chia sẻ, thu hồi ≤ 5 phút (F5, N5)

**Nguồn quyền:** nhóm Entra ID → bảng ánh xạ `group → {role, regions}` trong semantic/policy config. `Exec` = tất cả vùng; `RegionManager` = danh sách vùng theo nhóm.

**Thực thi phía server (mọi request):**
1. Xác thực JWT (issuer, audience, chữ ký) — chỉ dùng để biết *ai*, không dùng để biết *được xem gì*.
2. Entitlement Service trả `scope = {roles, regions, accountEnabled}` từ Redis, **TTL 60s**.
3. Query Service **luôn** chèn predicate `region IN (:allowed)` do compiler sinh (không phải LLM), giao với filter của intent. Intent đòi vùng ngoài scope → loại vùng đó và gắn banner "đã giới hạn theo quyền".
4. Defense-in-depth (nếu kho hỗ trợ): view RLS trong kho đọc `SESSION_CONTEXT('allowed_regions')` mà Query Service đặt cho mỗi phiên truy vấn.

**Đồng bộ thu hồi:**
- Microsoft Graph **change notifications** cho membership của các nhóm liên quan + **delta query mỗi 2 phút** (dự phòng khi mất notification) + theo dõi `accountEnabled`.
- Khi có thay đổi: cập nhật bảng entitlement, **xóa ngay** khóa entitlement trong Redis.
- Thời gian hiệu lực xấu nhất ≈ delta 2 phút + TTL 60s + lan truyền ≈ **3–4 phút < 5 phút**.

**Chia sẻ dashboard:** ACL lưu *định nghĩa*, không lưu dữ liệu. Mở dashboard = (a) kiểm tra ACL hiện tại (share còn hiệu lực, người xem còn trong nhóm được chia sẻ) → (b) mỗi tile chạy với **scope của người xem**. Quyền của người tạo không bao giờ được "mượn".

**Cache và thu hồi:**
- Khóa result cache = `hash(sql_chuẩn_hóa, scope_hash, data_version)`. Kiểm tra quyền xảy ra **trước** khi đọc cache, nên người bị thu hồi tính ra scope mới → khóa khác → không đọc được kết quả cũ.
- Lịch sử chat không lưu kết quả; mở lại hội thoại = chạy lại intent theo quyền hiện tại.
- HTTP: `Cache-Control: private, no-store` cho API dữ liệu; Front Door không cache `/api/*`. Trang đang mở sẽ nhận `403` ở lần refresh/tile tiếp theo.

### 3.5 Mở lại dashboard đã lưu & độ mới (N4, N7)

> 📐 Sequence diagram: **[diagrams/dashboard-reopen-flow.md](diagrams/dashboard-reopen-flow.md)** — ACL + scope người xem → 6 tile song song, cache hit/miss, single-flight, bulkhead.

- **Single-flight:** khi nhiều người mở cùng dashboard với cùng scope, chỉ 1 truy vấn/tile chạy. Các lượt còn lại chờ kết quả rồi đọc cache.
- **Bulkhead:** tối đa 16–32 truy vấn đồng thời tới kho (theo workload group được cấp phía KH); dùng hàng riêng cho câu hỏi từ chat và lượt mở dashboard đã lưu. Theo dõi riêng thời gian chờ của yêu cầu tạo dashboard và câu hỏi văn bản dưới tải N3.
- **Stream từng tile** để người dùng thấy dần; p95 đo tại thời điểm tile thứ 6 hiển thị.

**Độ mới ≤ 15 phút (data_version):**
1. Refresh Worker poll watermark của kho **mỗi 1 phút** (hoặc nhận sự kiện từ pipeline).
2. Watermark đổi → tạo `data_version` mới (ở trạng thái *warming*) → đẩy job prewarm vào Service Bus cho **top-N tile** (theo lượt mở 7 ngày) × **scope đang hoạt động**. Ví dụ 200 tile × 15 scope = 3.000 truy vấn ÷ 16 đồng thời × ~1s ≈ **3–4 phút**.
3. Chuyển con trỏ `current_data_version` khi prewarm xong **hoặc sau 10 phút**, cái nào đến trước. Trong lúc warming vẫn phục vụ version cũ (nhãn as-of cũ hiển thị đúng).
4. Độ trễ xấu nhất = 1 phút phát hiện + 10 phút → **≤ 11 phút < 15 phút**. Cảnh báo nếu `now − as_of_watermark_switch > 12 phút`.

### 3.6 Độ đúng (N8)

- **Bộ câu hỏi chuẩn** (golden set, ~100–300 câu) lưu kèm intent kỳ vọng và tham chiếu tới báo cáo đối chiếu (giá trị, kỳ báo cáo, phạm vi). Bao gồm yêu cầu vẽ biểu đồ và câu hỏi văn bản dùng cùng chỉ số để kiểm tra dạng trả lời.
- Ba mức kiểm tra:
  1. **Intent match** (mỗi PR thay đổi prompt/model/semantic model): intent sinh ra == intent kỳ vọng, gồm `response_kind`.
  2. **Value match** (hằng ngày, sau refresh, trên dữ liệu thật): giá trị, kỳ, phạm vi khớp báo cáo đối chiếu (dung sai làm tròn đã thống nhất).
  3. **Scope match:** chạy lại golden set dưới vai trò Exec và từng RegionManager mẫu; kết quả phải khác đúng như phạm vi quyền.
- Cổng phát hành: < 100% khớp → không promote. Pin **phiên bản model**, temperature 0.
- Giảm sai số tận gốc: LLM chỉ chọn ID trong catalog; công thức chỉ số nằm ở semantic layer (một định nghĩa dùng chung cho chat, dashboard, golden set).

---

## 4. Bảo mật hệ thống (N2)

| Yêu cầu | Biện pháp |
|---|---|
| Read-only với kho | Managed identity riêng của Query Service/Worker chỉ có `SELECT` trên schema view/aggregate đã thống nhất; không có quyền DDL/DML. Compiler chỉ sinh `SELECT`; thêm `statement timeout`, row limit, bộ phân tích SQL từ chối mọi câu không phải `SELECT`. |
| Kiểm tra quyền phía server | §3.4; frontend chỉ ẩn/hiện UI, không là nơi kiểm quyền. |
| Xử lý nội bộ, mạng riêng | Container Apps môi trường *internal* trong VNet; private endpoint cho SQL, Redis, Service Bus, Key Vault, Storage, Azure OpenAI, kho; tắt public network access; ingress duy nhất là Front Door Premium qua Private Link; egress qua Azure Firewall/NAT, chỉ cho phép Entra/Graph và các endpoint cần thiết. |
| Mã hóa khi truyền | TLS 1.2+ end-to-end (Front Door → Container Apps → dịch vụ PaaS), Redis TLS-only, SQL `Encrypt=True`. |
| Mã hóa khi lưu | SQL TDE, Redis/Storage/Service Bus encryption at rest; CMK trong Key Vault nếu KH yêu cầu. |
| Không dùng dữ liệu để huấn luyện | Azure OpenAI không dùng dữ liệu khách hàng để huấn luyện; không fine-tune với dữ liệu KH; modified abuse monitoring; không lưu prompt. Ghi vào hợp đồng/DPA. |
| Prompt injection | LLM không có tool ghi, không sinh SQL; đầu ra bị ràng JSON Schema + validate với catalog; mọi ID lạ bị loại. |
| Bí mật | Managed identity khắp nơi, Key Vault cho phần còn lại; không connection string có mật khẩu. |

---

## 5. Vận hành, kiểm toán, phục hồi

### 5.1 Kiểm toán 90 ngày (N6)

- Sự kiện: `query.executed`, `dashboard.opened|shared|unshared|saved`, `access.denied`, `llm.call` (qua Gateway), `guard.decision`, `entitlement.changed`.
- Trường: `actor_oid`, `timestamp`, `action`, `resource_id`, `scope` (vùng, metric ID, khoảng thời gian), `decision` (allow/deny/partial + lý do), `data_version`, `trace_id`, `semantic_version`, hash của intent.
- **Không ghi:** giá trị kết quả, câu hỏi thô (chỉ lưu bản đã làm sạch nếu cần, hoặc hash), placeholder map.
- Đường đi: service → Service Bus → writer → **Log Analytics custom table** (retention 90 ngày, RBAC theo bảng) + export **Blob immutable (WORM) 90 ngày**.

### 5.2 Giám sát & cảnh báo

| Tín hiệu | Ngưỡng cảnh báo |
|---|---|
| p95 mở lại dashboard đã lưu đủ 6 tile | > 6s trong 5 phút |
| p95 tạo và hiển thị dashboard từ câu hỏi | > 12s trong 5 phút |
| p95 hiển thị đầy đủ câu trả lời văn bản | > 12s trong 5 phút |
| Cache hit rate dashboard | < 80% |
| Hàng đợi bulkhead kho / truy vấn timeout | > 5% |
| LLM latency p95, tỷ lệ 429/5xx | > 6s / > 2% |
| Guard: tỷ lệ chặn UNKNOWN tăng đột biến | > 3× baseline (có thể là thay đổi dữ liệu/từ điển) |
| Gateway từ chối payload không nhãn | **> 0** (lỗi code, sev-1) |
| Độ trễ độ mới (now − watermark đã phục vụ) | > 12 phút |
| Độ trễ đồng bộ entitlement | > 3 phút |
| Golden set hằng ngày | < 100% |
| Availability synthetic (dashboard + chat) | theo SLO burn-rate |

Health checks: liveness/readiness cho mỗi Container App; readiness phụ thuộc Redis/SQL nhưng **không** phụ thuộc Azure OpenAI (để dashboard vẫn chạy khi LLM lỗi).

### 5.3 Sẵn sàng 99,5% (N9)

- Mọi thành phần zone-redundant: Container Apps (≥ 2 replica/app trải nhiều zone), SQL ZR, Managed Redis ZR, Service Bus Premium, Front Door (global).
- **Suy giảm từng phần:** LLM lỗi → chat báo tạm không khả dụng, dashboard và catalog vẫn chạy; kho chậm → phục vụ cache version hiện tại (as-of hiển thị rõ).
- SLO đo riêng cho dashboard và chat; ngân sách lỗi 3h39m/tháng.

### 5.4 Phục hồi: RTO 2h, RPO 24h (N10)

| Kịch bản | Cách phục hồi | RTO / RPO |
|---|---|---|
| Deploy lỗi | Container Apps revision rollback (chuyển traffic) | phút / 0 |
| Hỏng dữ liệu dashboard (bug, xóa nhầm) | SQL PITR về thời điểm trước sự cố (DB nhỏ < 10 GB) | < 1h / phút |
| Mất môi trường ứng dụng | IaC dựng lại + restore SQL + Redis rỗng (tự prewarm) | < 2h / phút |
| Thêm lớp an toàn cho RPO 24h | Export JSON dashboard hằng đêm ra Blob immutable (độc lập SQL backup) | — / ≤ 24h |
| Mất cả region (ngoài phạm vi "sự cố ứng dụng") | Geo-restore SQL + IaC ở region cặp | best-effort; nếu KH cần cam kết → thêm SQL failover group |

### 5.5 Triển khai

- CI: unit + contract test + **Guard leak test** (bộ câu hỏi chứa dữ liệu nhạy cảm/không xác định phải bị chặn 100%) + golden set intent match.
- CD: Container Apps revisions — **canary 10% → 50% → 100%** theo p95/lỗi, rollback tự động; semantic model publish theo cùng pipeline (có version, rollback được).
- Trước go-live và mỗi thay đổi lớn: dùng **Azure Load Testing** để mô phỏng đợt 40 yêu cầu, gồm 20 yêu cầu tạo dashboard và 20 câu hỏi văn bản gửi cùng lúc, cả với cache lạnh và cache ấm. Bài đo end-to-end dùng thời điểm gửi và thời điểm UI hiển thị đầy đủ trong trình duyệt. Nghiệm thu theo từng nhóm, ít nhất 95% yêu cầu trả đúng dạng và hiển thị đầy đủ trong 15s. Yêu cầu lỗi hoặc thiếu kết quả được tính là chưa hoàn tất. Đo riêng p95 mở lại dashboard đã lưu đủ 6 tile.

---

## 6. Bước 4 — Trade-off, rủi ro, hướng cải tiến

| Lựa chọn | Được | Mất / rủi ro | Giảm thiểu |
|---|---|---|---|
| LLM chỉ sinh intent, không viết SQL | An toàn, kiểm chứng được, đúng định nghĩa | Câu hỏi ngoài khả năng diễn đạt của DSL không trả lời được | Mở rộng DSL dần (top-N, so sánh kỳ, tỷ trọng); báo rõ "chưa hỗ trợ". |
| Diễn giải bằng template, không đưa kết quả cho LLM | Không rò rỉ | Lời văn kém tự nhiên/ít insight | Bổ sung template cho từng dạng số liệu được hỗ trợ. |
| Guard deny-by-default | Đáp ứng tuyệt đối N1 | Chặn nhầm (false positive) gây hỏi lại | Hỏi lại bằng UI chọn giá trị cục bộ; theo dõi tỷ lệ chặn; bổ sung allowlist. |
| Không có semantic layer thương mại (dbt SL/Cube/Power BI) | Toàn quyền kiểm soát luồng LLM, không phụ thuộc vendor | Tự xây compiler & bảo trì | Phạm vi DSL hẹp; có thể thay compiler bằng Cube/dbt SL sau, giữ intent. |
| Truy vấn trực tiếp kho + cache, không sao chép dữ liệu | Không thêm bản sao dữ liệu nhạy cảm; đơn giản | Phụ thuộc hiệu năng/concurrency của kho | Bảng tổng hợp (A4) + bulkhead; nếu load test fail → serving store riêng (Azure Data Explorer hoặc SQL Hyperscale) nạp bằng identity read-only. |
| Quyền từ cache TTL 60s | Nhanh, đạt ≤ 5 phút | Cửa sổ tối đa ~3–4 phút sau thu hồi | Đủ yêu cầu; có thể giảm TTL nếu KH muốn chặt hơn. |
| Một region zone-redundant | Chi phí & độ phức tạp vừa phải | Mất region → vượt RTO 2h | Ghi rõ phạm vi; thêm failover group nếu KH yêu cầu. |
| Không dùng Power BI Embedded | Không gửi kết quả cho Copilot, quyền và cache do ta kiểm soát | Tự làm phần dashboard UI | Dùng thư viện chart (ECharts/Vega-Lite); chart spec do ứng dụng sinh. |

**Hướng cải tiến:** mở rộng DSL (so sánh kỳ, phân rã đóng góp), verified queries do người dùng đề xuất + duyệt, export dashboard PDF/subscription email (đi qua cùng kiểm tra quyền), hỗ trợ thêm ngôn ngữ, semantic search trên catalog khi số metric lớn.

**Câu hỏi mở cho khách hàng:** loại kho và khả năng tạo bảng tổng hợp/watermark (A1, A3, A4); danh sách quy tắc phân loại và ai sở hữu (A6); nguồn ánh xạ vùng–người dùng (A5); tổng số người dùng/vùng (A2), số biểu đồ và truy vấn trên mỗi yêu cầu tạo dashboard (A7); định dạng báo cáo đối chiếu cho golden set; yêu cầu data residency (chọn region Azure/Data Zone).

---

## 7. Ma trận truy vết yêu cầu → thiết kế

| Yêu cầu | Đáp ứng tại |
|---|---|
| F1 hỏi tiếng Anh, hỏi tiếp | §3.2 (intent + patch) |
| F2 dashboard trực tiếp hoặc văn bản + định nghĩa, filter, as-of | §2.4 kết quả API và `meta`, §3.2 chọn dạng trả lời |
| F3 đa nghĩa, thiếu dữ liệu | §3.2 |
| F4 lưu dashboard vừa tạo, mở lại và chia sẻ | §2.4–2.5, §3.4 |
| F5 quyền theo vai trò/vùng, quyền hiện tại người xem | §3.4 |
| F6 Entra ID | §2.3, §3.4 |
| N1 dữ liệu tới LLM | §3.1 |
| N2 bảo mật hệ thống | §4 |
| N3/N4 20 tạo dashboard + 20 câu văn bản đồng thời, p95 theo từng luồng | §1.4 ước lượng, §3.2 ngân sách, §3.5 mở lại dashboard, §5.5 load test |
| N5 thu hồi ≤ 5 phút | §3.4 |
| N6 kiểm toán 90 ngày | §5.1 |
| N7 độ mới ≤ 15 phút | §3.5 |
| N8 độ đúng | §3.6 |
| N9 99,5% | §5.3 |
| N10 RTO 2h / RPO 24h | §5.4 |

---

## 8. Tự đánh giá theo Quick Diagnostic (system-design)

| Tiêu chí | Đạt? | Ở đâu |
|---|---|---|
| Yêu cầu chức năng & phi chức năng được liệt kê | ✅ | §1.1–1.3 |
| Có ước lượng QPS & lưu trữ | ✅ | §1.4 |
| Mọi thành phần có dự phòng | ✅ | §5.3 (zone-redundant; region là trade-off có ghi rõ) |
| Chiến lược scale cơ sở dữ liệu | ✅ | App DB: scale dọc (nhỏ); kho: bảng tổng hợp + bulkhead + phương án serving store (§6) |
| Cache cho đường đọc nhiều | ✅ | §3.5 |
| Đường bất đồng bộ dùng hàng đợi | ✅ | Prewarm, audit, sự kiện quyền qua Service Bus |
| Kế hoạch giám sát & cảnh báo | ✅ | §5.2 |
| Chiến lược triển khai | ✅ | §5.5 |

**Điểm: 8/8 → 10/10.** Rủi ro còn lại không nằm trong rubric nhưng cần xử lý trước khi cam kết số liệu: các giả định A1–A7 chưa được xác nhận, và các con số độ trễ ở §1.4/§3.2 là ước lượng — phải được chứng minh bằng load test trên kho thật.
