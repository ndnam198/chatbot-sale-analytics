# Thiết kế hệ thống: Chatbot phân tích bán hàng & Dashboard trên Azure

> Nguồn yêu cầu: [`requirement.md`](../requirement.md). Tài liệu đi theo quy trình 4 bước: (1) yêu cầu và ước lượng, (2) kiến trúc tổng thể, (3) đi sâu các thành phần khó, (4) trade-off và cải tiến.

## 0. Tóm tắt các quyết định chính

| # | Quyết định | Lý do ngắn |
|---|---|---|
| D1 | LLM không bao giờ viết SQL và không bao giờ thấy dữ liệu kinh doanh. LLM chỉ dịch câu hỏi (đã làm sạch) thành *Query Intent* JSON dựa trên metadata của semantic layer. Ứng dụng tự biên dịch intent → SQL, chạy truy vấn rồi hiển thị dashboard ngay cho yêu cầu biểu đồ hoặc trả lời bằng template cho câu hỏi dữ liệu. | Ràng buộc "dữ liệu nhạy cảm tuyệt đối không tới LLM" được bảo đảm bằng kiến trúc; bộ lọc chỉ là lớp thứ hai. Prompt-injection cũng không sinh được SQL tùy ý. |
| D2 | Mọi lời gọi mô hình đi qua một cổng duy nhất là LLM Gateway + Sensitivity Guard, deny-by-default. Chỉ managed identity của Gateway có quyền gọi Azure OpenAI (tắt key auth). | Chỉ có một điểm kiểm soát nên dễ kiểm chứng và dễ ghi kiểm toán. |
| D3 | Semantic layer có version (metric/dimension/phân loại/quan hệ khai báo bằng YAML trong git). | Trường và chỉ số sẽ thay đổi; một nguồn định nghĩa cho cả chatbot, dashboard và bộ câu hỏi chuẩn. |
| D4 | Dashboard tạo từ chat hiển thị ngay và chỉ được lưu khi người dùng yêu cầu. Bản lưu chỉ chứa *định nghĩa* (intent và chart spec). Mỗi lần mở lại, tile được tính theo quyền hiện tại của người xem. | "Dashboard, biểu đồ, câu trả lời luôn áp dụng quyền hiện tại của người xem". |
| D5 | Cache kết quả theo `(query, scope quyền, data_version)`, kiểm tra quyền *trước* khi đọc cache; prewarm sau mỗi lần kho cập nhật. | Giảm truy vấn lặp để đạt p95 8s khi mở lại và 15s khi hỏi, trong khi vẫn đúng quyền và đủ mới. |
| D6 | Quyền được tính phía server ở mỗi request từ cache entitlement TTL ngắn, đồng bộ từ Entra ID (Graph change notifications + delta poll). Không tin claim trong token cho phạm vi vùng. | Thu hồi quyền có hiệu lực ≤ 5 phút dù access token Entra sống 60–90 phút. |
| D7 | Một region, zone-redundant cho mọi thành phần; DR bằng IaC + PITR. | 99,5%/tháng và RTO 2h/RPO 24h không cần active-active đa region. |
| D8 | Azure là nền (mạng, identity, compute, phần cứng). Dùng mã nguồn mở (OSS) chạy trên Azure khi OSS rẻ hơn rõ rệt và không thêm thành phần stateful/bảo mật phải tự vận hành (v2): PostgreSQL Flexible thay Azure SQL, hàng đợi job trong PostgreSQL thay Service Bus Premium, nhãn trong semantic YAML thay Purview, k6 thay Azure Load Testing. | Tiết kiệm ước tính ~0,9–1,3K USD/tháng (§2.6) mà vẫn giữ mọi NFR. Những chỗ OSS không đáng (WAF, LLM, Redis, Key Vault, Monitor) vẫn dùng Azure. |

## 1. Bước 1: Yêu cầu, giả định, ước lượng

### 1.1 Yêu cầu chức năng

| ID | Yêu cầu |
|---|---|
| F1 | Hỏi bằng tiếng Anh; hỏi tiếp dựa trên ngữ cảnh câu trước (lọc lại, thêm chỉ số, đổi chiều phân tích). |
| F2 | Câu trả lời cần biểu đồ → tạo và hiển thị dashboard trực tiếp. Câu hỏi tra cứu hoặc giải thích số liệu → trả văn bản. Cả hai kèm định nghĩa chỉ số, bộ lọc đã áp dụng và thời điểm dữ liệu (as-of). |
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
| A2 | Tổng người dùng ~1.000; số vùng ~10–20; ~10–15 tổ hợp phạm vi quyền khác nhau. | Số scope lớn hơn thì tỷ lệ cache hit giảm và prewarm cần nhiều năng lực hơn. |
| A3 | Pipeline nạp kho ghi một watermark (bảng `etl_load_log` hoặc sự kiện) khi hoàn tất mỗi lần cập nhật. | Nếu không có thì phải dò `MAX(updated_at)`, vừa chậm vừa kém tin cậy. |
| A4 | Đội dữ liệu có thể tạo bảng/view tổng hợp (ví dụ theo ngày × vùng × sản phẩm × kênh) trong kho. Ứng dụng vẫn chỉ đọc. | Nếu không: cần serving store riêng của ứng dụng (xem §6). |
| A5 | Phân quyền vùng được quản lý bằng nhóm Entra ID (vd. `SG-Sales-Exec`, `SG-Sales-Region-USCentral`). | Nếu nằm ở hệ thống khác thì thêm connector đồng bộ, cơ chế cache TTL giữ nguyên. |
| A6 | Quy tắc phân loại dữ liệu ở mức cột/chỉ số đã có (có thể từ Microsoft Purview). | Nếu chưa có thì không column nào được coi là LLM-safe (deny-by-default); chatbot vẫn chạy nhưng có ít ngữ cảnh. |
| A7 | Mỗi yêu cầu tạo dashboard trong đợt 40 người sinh một biểu đồ từ một truy vấn; mỗi câu hỏi văn bản dùng một truy vấn. | Nếu một yêu cầu cần nhiều truy vấn, số lượt truy cập kho tăng theo tổng số truy vấn của cả đợt. Đo lại p95 với số biểu đồ thực tế. |

### 1.4 Ước lượng (back-of-the-envelope)

**Đợt gửi câu hỏi đồng thời (N3)**
- 40 yêu cầu đồng thời vào Chat Orchestrator. Theo A7, 20 dashboard × 1 truy vấn + 20 câu văn bản × 1 truy vấn = 40 lượt tra cache kết quả. Nếu cache lạnh và 40 khóa đều khác nhau, kho nhận tối đa 40 truy vấn, chưa tính thử lại. Bulkhead chỉ cho 32 truy vấn chạy cùng lúc (§3.5), nên khi cả 40 đến kho một lượt thì ít nhất 8 truy vấn phải xếp hàng.
- Mỗi câu gọi LLM một lần để sinh intent, nên một đợt có tối đa 40 lời gọi LLM chính. Mỗi lời gọi gồm prompt ~5K token và output ~0,5K token, cả đợt khoảng 220K token. Nếu mỗi phút có một đợt, tải ước tính là 220K TPM và 40 request/phút, chưa tính retry; dự phòng 2× là khoảng 440K TPM và 80 request/phút. Khi load test cần đo cả lúc các lời gọi dồn về cùng lúc, thời gian chờ và tỷ lệ 429.
- QPS trung bình tùy vào tần suất các đợt. Một đợt mỗi phút cho trung bình ~0,67 câu/giây, nhưng khi kiểm thử N3 thì 40 câu vẫn được gửi cùng một lúc.

**Mở lại dashboard đã lưu**
- ~30 dashboard phổ biến × 6 tile × ~15 scope ≈ 2.700 khóa có thể prewarm. Với dashboard phổ biến đã lưu, giả định tỷ lệ cache hit ≥ 90%. Dashboard mới tạo có thể cần những khóa chưa có trong cache.
- Ước tính một tile lấy từ cache mất ~20–50 ms, một tile cold chạy trên bảng tổng hợp mất ~0,5–3s, chưa tính thời gian xếp hàng. Sáu tile chạy song song nên thời gian mở lại do tile hiển thị cuối cùng quyết định.

**Lưu trữ của ứng dụng** (kho 100M giao dịch là của khách hàng, không sao chép)

| Dữ liệu | Công thức | Ước lượng |
|---|---|---|
| Dashboard & tile | 1.000 user × 20 dashboard × 6 tile × 2 KB | ~240 MB |
| Trạng thái hội thoại (intent, không có kết quả) | 1.000 × 20 câu/ngày × 4 KB × 90 ngày | ~7 GB |
| Nhật ký kiểm toán | ~70K sự kiện/ngày × 1 KB × 90 ngày | ~6–7 GB |
| Result cache (Redis) | ~10K khóa × ~50 KB | < 1 GB → Redis 3–6 GB |

**Kết luận ước lượng:** với đợt 40 yêu cầu, hai nút thắt cần đo là truy vấn trên kho 100M dòng và độ trễ LLM. Tải này không cần sharding. Thứ cần có là cache, bảng tổng hợp, giới hạn truy vấn đồng thời và LLM throughput ổn định.

## 2. Bước 2: Kiến trúc tổng thể

### 2.1 Nguyên tắc

1. **Tách mặt phẳng dữ liệu khỏi mặt phẳng LLM.** LLM làm việc trên *metadata đã phân loại an toàn*; dữ liệu đi đường riêng từ kho → Query Service → trình duyệt.
2. **Deny-by-default** ở cả hai chỗ: quyền xem dữ liệu và quyền gửi nội dung tới LLM.
3. **Quyền của người xem, tại thời điểm xem.** Không lưu dữ liệu đã render; không tin quyền của người tạo dashboard.
4. **Cấu hình thay vì code** cho metric/trường (semantic layer có version).

### 2.2 Sơ đồ

> Sơ đồ kiến trúc hiện hành (v2): [diagrams/architecture-overview-v2.md](diagrams/architecture-overview-v2.md). Luồng chính: người dùng → Front Door → Container Apps trong VNet → Azure OpenAI / Redis / PostgreSQL (metadata + job queue) / kho dữ liệu. Thành phần OSS được tô xanh.
>
> Bản v1 dùng toàn dịch vụ Azure (Azure SQL, Service Bus Premium, Purview), giữ lại để so sánh: [diagrams/architecture-overview.md](diagrams/architecture-overview.md).

### 2.3 Dịch vụ được chọn và lý do

> Bảng theo v2. Cột "Phương án đã cân nhắc" có cả dịch vụ Azure của v1 lẫn phương án OSS thay thế; chi phí và tiêu chí chọn Azure/OSS nằm ở §2.6. Ký hiệu: 🟢 OSS chạy trên Azure, 🔷 dịch vụ Azure.

| Nhu cầu | Dịch vụ | Lý do chọn | Phương án đã cân nhắc |
|---|---|---|---|
| Đăng nhập | 🔷 Microsoft Entra ID (app registration, app roles, security groups) | Yêu cầu bắt buộc; SSO, MFA, Conditional Access. | Không có (bắt buộc theo đề; Keycloak không được xét) |
| Ingress | 🔷 Azure Front Door Premium + WAF với Private Link origin | Chỉ một điểm vào public, WAF managed rules, DDoS ở edge, TLS; backend không có IP public. | Application Gateway WAF v2 (nếu chỉ truy cập nội bộ qua VPN/ExpressRoute); 🟢 Traefik/NGINX + Coraza WAF (OWASP CRS) sau Azure Load Balancer, rẻ hơn nhưng đội phải tự vận hành lớp bảo mật biên (§2.6). |
| Compute | 🔷 Azure Container Apps (môi trường *internal*, workload profiles, zone-redundant) | Microservice nhẹ, autoscale KEDA theo HTTP/queue, revisions cho blue-green/canary, ít vận hành hơn AKS. Bản thân ACA dựng trên OSS (KEDA, Envoy) nên container chuyển sang Kubernetes được. | 🟢 AKS + KEDA (Kubernetes OSS; thêm chi phí vận hành cho tải hiện tại); App Service (khó tách nhiều worker). |
| LLM | 🔷 Azure OpenAI trong Azure AI Foundry, model GPT-4.1-class (hoặc model GA mới nhất tại thời điểm triển khai), structured outputs, private endpoint, `disableLocalAuth` | Chạy trên Azure; dữ liệu không dùng huấn luyện; hỗ trợ JSON schema output cho intent; không phải vận hành GPU. Xin modified abuse monitoring để prompt không bị lưu 30 ngày. LLM Gateway gọi qua API OpenAI-compatible nên đổi provider chỉ là cấu hình. | Copilot trong Power BI / Fabric (gửi dữ liệu kết quả vào LLM, vi phạm N1); 🟢 model open-weight (Qwen/Llama/Mistral) trên vLLM chạy GPU VM Azure, chuyển sang khi hóa đơn token vượt chi phí 2 GPU VM (§2.6). |
| Phát hiện dữ liệu nhạy cảm | 🟢 Microsoft Presidio (OSS) chạy trong VNet, cùng từ điển giá trị và quy tắc phân loại của khách hàng | Phát hiện ngay trong mạng riêng nên câu hỏi thô không ra dịch vụ ngoài; tùy biến được recognizer; không tính phí theo lượt. | Container Azure AI Language PII (trả phí, ít tùy biến); gọi Azure AI Language PII SaaS (câu hỏi thô rời khỏi ranh giới ứng dụng). |
| Nhãn phân loại | 🟢 Khai báo trong semantic YAML (git), review qua PR, CI kiểm tra mọi cột/metric đều có nhãn | Semantic layer vốn đã là nguồn duy nhất cho metric; nhãn đi cùng version, rollback cùng nhau; không tốn phí dịch vụ. | 🔷 Microsoft Purview: chỉ dùng làm nguồn import nếu KH đã có (v1 dùng làm nguồn chính); 🟢 OpenMetadata/DataHub (khi KH cần data catalog có UI cho nhiều hệ thống). |
| Metadata ứng dụng | 🟢 Azure Database for PostgreSQL Flexible Server (General Purpose, zone-redundant HA, encryption at rest, PITR 35 ngày, Entra auth, private access) | Quan hệ: dashboard–tile–share–ACL; transaction; `JSONB` cho intent/chart spec; engine OSS nên không lock-in, nhưng Azure vẫn vận hành (backup, HA, patch). Rẻ hơn Azure SQL cùng cấu hình (§2.6). | 🔷 Azure SQL Database (v1); Cosmos DB (không cần scale ngang, ACL/join phù hợp SQL hơn); PostgreSQL tự cài trên VM (phải tự lo HA/backup, không đáng). |
| Cache | 🔷 Azure Managed Redis (zone-redundant, private endpoint, Entra auth) | Result cache, entitlement cache, single-flight lock. | Azure Cache for Redis (đang trong lộ trình ngừng); 🟢 Valkey/Redis OSS tự chạy: dùng cho dev/test, không dùng ở prod (stateful, HA đa zone phải tự làm, §2.6). |
| Hàng đợi | 🟢 Bảng job queue trong chính PostgreSQL (`SELECT … FOR UPDATE SKIP LOCKED`, thư viện kiểu Procrastinate hoặc tự viết), KEDA `postgresql` scaler | Tải rất nhỏ (~1 job/giây trung bình, vài nghìn job/giờ khi prewarm); enqueue trong cùng transaction với thay đổi dữ liệu (transactional outbox) nên không mất sự kiện audit/share; không thêm dịch vụ hay private endpoint nào. | 🔷 Service Bus Premium (v1; ~680 USD/tháng chỉ để có private endpoint); 🔷 Storage Queue (rẻ, có private endpoint, nhưng không có dead-letter/transaction với DB); 🟢 RabbitMQ/NATS JetStream tự chạy (thêm thành phần stateful). |
| Bí mật | 🔷 Key Vault + Managed Identity | Không có secret trong code; khóa CMK nếu KH yêu cầu; chi phí chỉ vài USD/tháng. | 🟢 OpenBao (fork OSS của HashiCorp Vault): phải tự vận hành một thành phần bảo mật cấp cao và đắt hơn Key Vault. |
| Quan sát & kiểm toán | 🔷 Application Insights (SDK OpenTelemetry) + Log Analytics (bảng audit tùy biến, retention 90 ngày) + export Blob immutable | Một chỗ truy vấn KQL; retention theo bảng; WORM cho bằng chứng kiểm toán. SDK OTel giữ khả năng đổi backend. | 🟢 OTel Collector + Grafana stack (Prometheus, Loki, Tempo, Grafana; Loki/Tempo lưu trên Blob), chuyển sang khi telemetry > ~10 GB/ngày (§2.6). Audit vẫn ở Log Analytics + Blob. |
| Kiểm thử tải | 🟢 k6 (kèm module browser) chạy dưới dạng Container Apps Job trong VNet, script lưu trong git | Đo được thời điểm UI hiển thị đủ trong trình duyệt (đúng định nghĩa N4), chạy từ trong mạng riêng, chạy trong CI, không phí theo virtual-user-hour. | 🔷 Azure Load Testing (JMeter/Locust, mạnh về tải HTTP, nhưng không đo thời điểm render trên trình duyệt). |
| IaC/CI-CD | 🟢 OpenTofu/Terraform (azurerm provider) + GitHub Actions/Azure DevOps | Dựng lại toàn bộ môi trường trong < 1h (phục vụ RTO); cùng công cụ đã dùng ở GCP. | 🔷 Bicep (chỉ cho Azure, không cần state file). |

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

Chat trả `result.kind = "text"` với nội dung văn bản, hoặc `result.kind = "dashboard"` với danh sách tile chứa chart spec và dữ liệu để trình duyệt hiển thị ngay. Dashboard tạo từ chat chưa có ID. Nó chỉ được lưu khi người dùng bấm **Lưu**, lúc đó trình duyệt gọi `POST /api/dashboards` với định nghĩa dashboard.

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

### 2.5 Mô hình dữ liệu ứng dụng (Azure Database for PostgreSQL)

```
dashboard(id, owner_oid, title, semantic_version, created_at, updated_at, version)   -- version: optimistic locking
tile(id, dashboard_id, position, intent JSONB, chart_spec JSONB, semantic_version)
share(dashboard_id, principal_id, principal_type[user|group], role[viewer|editor], granted_by, granted_at)
conversation(id, owner_oid, created_at)
turn(id, conversation_id, seq, sanitized_question, intent JSONB, status, created_at)   -- không lưu kết quả dữ liệu
semantic_model(version, yaml_blob_ref, published_at, published_by)
golden_question(id, question, expected_intent JSONB, expected_value_ref, scope)
job(id, queue[prewarm|audit|entitlement], payload JSONB, status, attempts, run_after, locked_until, created_at)
    -- hàng đợi: worker lấy job bằng SELECT … FOR UPDATE SKIP LOCKED; attempts > N → status = dead (dead-letter)
    -- payload chỉ chứa ID (tile_id, scope_hash, data_version, event id), không chứa dữ liệu kinh doanh
```

Vì `job` nằm cùng DB, thao tác "chia sẻ dashboard" ghi bản ghi `share` và sự kiện audit `dashboard.shared` trong cùng một transaction (transactional outbox). Hai bản ghi cùng thành công hoặc cùng thất bại, nên không có share nào thiếu audit và ngược lại.

### 2.6 Azure hay mã nguồn mở? Rà soát chi phí (v2)

v1 dùng toàn dịch vụ Azure. v2 rà lại từng dịch vụ và đổi sang phần mềm mã nguồn mở (OSS) ở những chỗ có OSS làm được gần tương đương, chạy được trên hạ tầng Azure, rẻ hơn và không làm yếu NFR. VNet/Private Link, Entra ID/Managed Identity, Container Apps và phần cứng vẫn là Azure; OSS chỉ thay phần mềm chạy bên trên.

Có ba mức "dùng OSS trên Azure", khác nhau ở chỗ ai chịu vận hành:

| Mức | Ví dụ | Ai vận hành (backup, HA, patch) | Khi nào hợp lý |
|---|---|---|---|
| A. Dịch vụ Azure managed chạy engine OSS | Azure Database for PostgreSQL Flexible Server | Azure | Gần như luôn tốt hơn bản độc quyền cùng chức năng nếu rẻ hơn: không lock-in, vẫn không phải tự vận hành. ≈ Cloud SQL for PostgreSQL bên GCP. |
| B. Thư viện / pattern OSS trong thành phần đã có | Job queue bằng bảng PostgreSQL, Presidio trong Guard, nhãn trong YAML | Đội ứng dụng, nhưng không thêm thành phần hạ tầng nào | Khi tải nhỏ và thành phần sẵn có gánh được. |
| C. Tự chạy server OSS trên ACA/AKS/VM | Valkey, RabbitMQ, Grafana stack, vLLM trên GPU VM, Traefik + Coraza WAF | Đội ứng dụng: HA đa zone, backup, nâng cấp, vá bảo mật, trực sự cố | Chỉ khi tiết kiệm lớn hơn hẳn công vận hành, hoặc có năng lực mà Azure không có. Container Apps không có StatefulSet như Kubernetes nên chạy thành phần stateful ở đây càng khó. |

OSS chỉ thành lựa chọn chính khi đạt cả bốn tiêu chí: (1) vẫn tiết kiệm rõ sau khi trừ công vận hành; (2) đội không phải tự vận hành ở prod một thành phần stateful hoặc quan trọng về bảo mật (WAF, secret, LLM boundary); (3) không làm yếu N1, N2, N5, N9, N10; (4) đội có kỹ năng với công cụ đó (đội đã quen PostgreSQL, Terraform, Grafana từ GCP).

Rà soát từng dịch vụ (chi phí là ước tính theo giá niêm yết pay-as-you-go, USD/tháng, chưa xác minh; cần kiểm lại bằng Azure Pricing Calculator cho region thực tế):

| Thành phần | Azure (v1) | OSS thay thế | Mức trùng chức năng | Chi phí ước tính: Azure → OSS | OSS tốt hơn khi | Chọn ở v2 |
|---|---|---|---|---|---|---|
| Hàng đợi | Service Bus Premium 1 MU | Bảng job trong PostgreSQL (mức B) | Đủ cho queue, retry, dead-letter, delay. Thiếu pub/sub fan-out, session, throughput lớn | ~680 → ~0 (dùng DB sẵn có) | Tải < vài trăm job/giây và không cần topic/subscription. Hệ này ~1 job/giây. Service Bus Standard rẻ nhưng không có private endpoint (vi phạm N2), nên v1 buộc phải lên Premium | 🟢 OSS |
| Metadata ứng dụng | Azure SQL DB GP 2 vCore, zone-redundant | PostgreSQL Flexible GP 2 vCore + zone-redundant HA (mức A) | Tương đương: transaction, PITR, HA, Entra auth, private access, encryption at rest | ~450–550 → ~270–320 | Gần như luôn, trừ khi KH bắt buộc SQL Server hoặc đã có license (Azure Hybrid Benefit) | 🟢 OSS (engine) |
| Nhãn phân loại | Microsoft Purview | Nhãn trong semantic YAML (mức B); OpenMetadata/DataHub (mức C) | Đủ cho nhu cầu của hệ này (nhãn cột + metric). Thiếu tự động quét/phát hiện trên toàn kho | Vài trăm (nếu mua mới) → 0 | KH chưa có Purview. Nếu KH đã trả tiền Purview thì import nhãn vào YAML, không trả thêm | 🟢 OSS; Purview là nguồn import tùy chọn |
| Phát hiện PII | Azure AI Language PII (container) | Microsoft Presidio (mức B) | Tương đương cho tiếng Anh; Presidio tùy biến recognizer dễ hơn | Phí theo lượt → 0 | Luôn (đã là lựa chọn ở v1) | 🟢 OSS (giữ nguyên) |
| Kiểm thử tải | Azure Load Testing | k6 + k6 browser trong Container Apps Job | k6 hơn ở chỗ đo được thời điểm render trên trình duyệt | Thấp (vài chục) → gần 0 | Lý do chính là đo đúng được N4; giá là phụ | 🟢 OSS |
| IaC | Bicep | OpenTofu/Terraform | Tương đương cho Azure | 0 → 0 | Đội đã quen Terraform từ GCP; một công cụ cho nhiều cloud | 🟢 OSS |
| Ingress + WAF | Front Door Premium + WAF | Traefik/NGINX + Coraza (OWASP CRS) sau Azure Load Balancer (mức C) | Thiếu: DDoS ở edge toàn cầu, managed rule set tự cập nhật, Private Link tới ACA internal | ~350+ → ~100–150 compute + công vận hành | Khi chỉ truy cập nội bộ qua VPN, dù lúc đó Application Gateway (Azure) vẫn đơn giản hơn | 🔷 Azure. Đây là cửa vào public duy nhất, sai một rule là lộ hệ thống |
| Compute | Container Apps | AKS + KEDA | AKS linh hoạt hơn (StatefulSet, operator) | Tương đương phần node; AKS thêm công vận hành cluster | Khi cần chạy nhiều thành phần stateful tự quản (Valkey, Grafana stack, vLLM); lúc đó đổi sang AKS hợp lý hơn | 🔷 Azure (ACA vốn dựng trên KEDA/Envoy OSS) |
| LLM | Azure OpenAI | vLLM + model open-weight (Qwen/Llama/Mistral 30–70B) trên GPU VM Azure (mức C) | Intent JSON là bài toán hẹp, model mở + constrained decoding làm được; chất lượng phải qua golden set 100% | Token: giả sử 20K câu/ngày × 5,5K token ≈ ~2–8K tùy model và prompt caching (ước tính) → 2 GPU VM A100 (một mỗi zone) ≈ ~5–6K cố định | Hóa đơn token ổn định ở mức vượt chi phí 2 GPU VM, và model mở đạt 100% golden set. Lợi thêm: không có prompt nào rời VNet | 🔷 Azure lúc đầu. Trước đó nên thử các cách rẻ hơn: model mini, prompt caching cho phần catalog tĩnh, verified queries bỏ qua LLM. Gateway giữ API OpenAI-compatible để đổi sang vLLM chỉ bằng cấu hình |
| Cache | Azure Managed Redis (ZR) | Valkey/Redis OSS trên ACA (mức C) | Tương đương về lệnh; thiếu HA đa zone + failover managed, Entra auth | ~150–400 → ~50–100 | Dev/test: luôn. Prod: chỉ khi đã chạy AKS và có operator HA | 🔷 Azure cho prod; 🟢 Valkey cho dev/test |
| Bí mật | Key Vault | OpenBao (mức C) | Tương đương; OpenBao mạnh hơn về dynamic secret | ~5 → ~100+ compute + vận hành | Gần như không bao giờ trên Azure | 🔷 Azure. Ở đây bản OSS đắt hơn bản Azure |
| Telemetry | App Insights + Log Analytics | OTel Collector + Prometheus/Loki/Tempo/Grafana, lưu trên Blob (mức C) | Tương đương; đội đã quen Grafana | Giả sử 1–3 GB/ngày ≈ 70–250 → ~100–200 compute + vận hành | Khi telemetry > ~10 GB/ngày (Log Analytics ~700+ USD/tháng). Code đã dùng OTel SDK nên chỉ đổi exporter | 🔷 Azure; xem lại khi lượng log tăng |
| Audit 90 ngày | Log Analytics custom table + Blob immutable | Bảng PostgreSQL + Blob immutable | Tương đương; Log Analytics có RBAC theo bảng | ~5–10 (≈70 MB/ngày) → 0 | Không đáng: chi phí nhỏ, bằng chứng tuân thủ nên ở nơi tách khỏi DB ứng dụng | 🔷 Azure |
| Đăng nhập | Entra ID | Keycloak | — | — | Không áp dụng: đề bắt buộc Entra ID | 🔷 Azure |

**Tổng tiết kiệm ước tính của v2:** Service Bus (~680) + chênh lệch Azure SQL → PostgreSQL (~150–250) + Purview nếu KH chưa có (~vài trăm) ≈ 0,9–1,3K USD/tháng, và không thêm thành phần stateful nào phải tự vận hành. Con số này chỉ để định hướng, cần xác minh bằng Pricing Calculator.

Những chỗ khác đổi theo v2:
- Prewarm, audit, sự kiện quyền đi qua bảng `job` trong PostgreSQL thay vì Service Bus (§2.5, §3.5, §5.1). KEDA `postgresql` scaler đếm job `pending` để scale worker, tương tự HPA theo queue length bên GKE.
- Cả metadata lẫn hàng đợi giờ phụ thuộc PostgreSQL. Điều này chấp nhận được: DB metadata vốn đã nằm trên đường mở dashboard (DB lỗi thì dashboard cũng lỗi), nên đặt thêm hàng đợi vào đó không tăng số thành phần có thể hỏng.
- Phục hồi dùng PITR và zone-redundant HA của PostgreSQL Flexible thay cho Azure SQL (§5.3, §5.4).

**Đối chiếu sang GCP:** Front Door + WAF ≈ Cloud Load Balancing + Cloud Armor; Container Apps ≈ Cloud Run (KEDA ≈ HPA theo metric ngoài); PostgreSQL Flexible ≈ Cloud SQL for PostgreSQL; Service Bus ≈ Pub/Sub / Cloud Tasks; Managed Redis ≈ Memorystore; Key Vault ≈ Secret Manager + Cloud KMS; Log Analytics/KQL ≈ Cloud Logging / Coralogix; Purview ≈ Dataplex; Managed Identity ≈ Workload Identity.

## 3. Bước 3: Đi sâu các thành phần quan trọng

### 3.1 Ranh giới dữ liệu với LLM (N1): thành phần rủi ro nhất

#### 3.1.1 LLM thấy gì và không thấy gì

| Nội dung | Gửi tới LLM? | Cách xử lý |
|---|---|---|
| System prompt, schema của Query Intent | Có | Tĩnh, đã review. |
| Catalog metric/dimension (tên, mô tả, đồng nghĩa, quan hệ) | Chỉ mục có nhãn `llm_safe=true` | Lấy từ semantic layer; mục chưa có nhãn → bị loại. |
| Giá trị dimension (vd. "US Central") | Chỉ khi giá trị thuộc allowlist an toàn; ngược lại thay bằng placeholder `<V1>` | Ánh xạ placeholder ↔ giá trị thật giữ trong ứng dụng. |
| Câu hỏi người dùng | Bản đã làm sạch | Guard thay các span nhạy cảm/không xác định bằng placeholder. |
| Lịch sử hội thoại | Chỉ câu hỏi đã làm sạch + intent JSON của lượt trước | Không bao giờ gửi kết quả lượt trước. |
| Ví dụ few-shot | Câu hỏi + intent mẫu viết tay, không có số liệu thật | Review như code. |
| Kết quả truy vấn | Không | Ứng dụng dùng kết quả để điền template văn bản hoặc vẽ dashboard. |
| Kết quả tool (lỗi validate, "metric không tồn tại"...) | Có, sau khi qua Guard | Chỉ chứa ID/metadata, không chứa giá trị dữ liệu. |

#### 3.1.2 Sensitivity Guard (deny-by-default)

Mọi nội dung đi tới LLM phải được đóng gói thành `SafeContent`, một kiểu dữ liệu chỉ Guard tạo được. LLM Gateway kiểm tra lại lần hai thay vì tin Orchestrator: payload nào có phần tử không mang nhãn `LLM_SAFE` đều bị từ chối.

Xử lý câu hỏi theo span:

1. **Chuẩn hóa & tách span** (token, cụm danh từ, số, email, ID…).
2. **Phân loại từng span**:
   - Từ vựng tiếng Anh thông thường, thuật ngữ trong catalog `llm_safe` → **SAFE**.
   - Khớp giá trị dimension trong allowlist an toàn (vd. tên vùng, kênh) → **SAFE** (hoặc placeholder nếu cấu hình yêu cầu).
   - Khớp giá trị của cột nhạy cảm (tên khách hàng, mã hợp đồng…) qua từ điển/bloom filter cập nhật từ kho → **SENSITIVE → placeholder `<CUSTOMER_1>`**, ánh xạ giữ local.
   - Presidio/recognizer phát hiện PII (email, số điện thoại, số thẻ, tên người…) → **SENSITIVE → placeholder**.
   - Không xếp được (danh từ riêng lạ, chuỗi số dài, mã không rõ) → **UNKNOWN → chặn**, thay bằng `<UNKNOWN_n>`.
3. Nếu span bị chặn là thông tin cần thiết (vd. LLM trả intent có `<UNKNOWN_1>` trong filter), ứng dụng hỏi lại người dùng bằng UI cục bộ để họ chọn giá trị từ danh sách được phép. Giá trị đó không được gửi cho LLM.
4. Ghi quyết định của Guard vào audit gồm số span theo loại, rule id và hash nội dung. Bản thân nội dung không được ghi.

> Ví dụ: "What was net revenue for **Acme Corp** in **US Central** last month?" → LLM nhận: "What was net revenue for `<CUSTOMER_1>` in US Central last month?" → intent `filters: [{dim: customer, values: ["<CUSTOMER_1>"]}, ...]` → Query Service thay `<CUSTOMER_1>` bằng `customer_id` thật khi biên dịch SQL (và vẫn kiểm tra quyền người xem với khách hàng đó).

#### 3.1.3 Phân loại số liệu tổng hợp

Nhãn của mỗi kết quả, kể cả số tổng hợp, bằng nhãn cao nhất (max) trong các metric, dimension và filter tham gia. Sau đó áp các quy tắc hạ nhãn khai báo trong semantic layer, ví dụ:
- `net_revenue` theo `region × month`: Internal → được phép hiển thị theo quyền người xem.
- Bất kỳ metric nào theo `customer`: Confidential, không bao giờ tới LLM.
- Nhóm có số giao dịch/khách hàng < k (vd. k = 10): giữ nhãn gốc (chống suy ngược).
- Không tính được nhãn (thiếu nhãn cột, metric mới chưa phân loại) → coi là Restricted.

#### 3.1.4 Diễn giải kết quả

Ứng dụng dùng kết quả truy vấn để điền template cho câu trả lời văn bản, ví dụ "Net revenue in US Central was $X in Oct 2026, down 3.2% from Sep 2026." Với dashboard, trình duyệt vẽ biểu đồ từ dữ liệu và chart spec do ứng dụng tạo.

#### 3.1.5 Cam kết nền tảng

- Azure OpenAI: dữ liệu prompt/completion không dùng huấn luyện; không fine-tune bằng dữ liệu khách hàng; đăng ký modified abuse monitoring (không lưu prompt); private endpoint; tắt public network access và key auth; chỉ managed identity của LLM Gateway có role `Cognitive Services OpenAI User`.
- Không bật logging prompt/response ở bất kỳ tầng nào (App Insights chỉ ghi metric: token, latency, mã lỗi).

### 3.2 Luồng câu hỏi, hỏi tiếp, đa nghĩa, thiếu dữ liệu (F1–F3, N4)

> Sequence diagram: [diagrams/chat-question-flow.md](diagrams/chat-question-flow.md). Luồng: Browser → BFF → Orchestrator → Guard → LLM → validate → Query Service → dashboard hoặc văn bản.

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

**Hỏi tiếp:** ở lượt 2 người dùng gõ "Only keep US central and add return rate". LLM nhận intent của lượt 1 cùng câu mới và trả về một patch:

```json
{ "type": "patch", "ops": [
  { "op": "add", "path": "/filters/-", "value": { "dim": "region", "op": "in", "values": ["US Central"] } },
  { "op": "add", "path": "/metrics/-", "value": "return_rate" } ] }
```

Ứng dụng áp patch để có intent mới, validate rồi chạy. Nếu người dùng chỉ đổi chỉ số hoặc bộ lọc, lượt hỏi tiếp giữ `response_kind` của lượt trước; câu nói rõ dạng kết quả như "Give me the numbers in text" thì đổi dạng kết quả qua patch. Trạng thái hội thoại lưu intent có cấu trúc để các lượt sau dựa vào.

**Đa nghĩa (F3)** được phát hiện ở hai lớp:
1. Tất định: thuật ngữ khớp > 1 metric trong catalog (vd. "revenue" → `gross_revenue` | `net_revenue`), hoặc kỳ thời gian mơ hồ ("last two quarters": đã đóng sổ hay gồm quý hiện tại?) → trả `clarification` với các lựa chọn lấy từ catalog, kèm định nghĩa.
2. LLM có thể trả `{"type":"clarification","options":[...]}`; option ID nào không có trong catalog sẽ bị loại.

**Thiếu dữ liệu (F3):** validator kiểm tra và trả thông báo cụ thể:
- metric/dimension không có trong semantic model ("Chưa có chỉ số *customer lifetime value*");
- không có đường join giữa metric và dimension ("*return_rate* không phân tích được theo *sales rep*");
- khoảng thời gian ngoài coverage (bảng coverage min/max date theo fact) ("Dữ liệu hoàn hàng chỉ có từ 2025-01");
- vùng ngoài quyền ("Bạn không có quyền xem vùng EU West", thông báo này tách bạch với "không có dữ liệu");
- kết quả rỗng hợp lệ ("Không có giao dịch thỏa bộ lọc").

**Chọn dạng trả lời:** ứng dụng kiểm tra `response_kind` theo intent và yêu cầu của người dùng. "Plot monthly net revenue by region" → `dashboard`. "What was net revenue in US Central last month?" → `text`. Một câu hỏi số liệu vẫn có thể trả văn bản khi truy vấn có chiều thời gian.

**Chọn biểu đồ:** với kết quả `dashboard`, ứng dụng tạo chart spec theo dạng dữ liệu (ví dụ chiều thời gian → line, nhóm phân loại ít giá trị → bar). Ứng dụng kiểm tra `chart_hint` trước khi dùng.

**Câu hỏi đã kiểm chứng (verified queries):** nếu câu hỏi khớp một câu hỏi chuẩn (embedding similarity, ngưỡng cao) và cần cùng dạng kết quả, ứng dụng dùng luôn intent đã kiểm chứng mà không gọi LLM. Cách này nhanh hơn và cho kết quả đúng như báo cáo đối chiếu.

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

Azure OpenAI dùng PTU (provisioned) hoặc Data Zone Standard. Sizing ban đầu lấy theo §1.4, sau đó đo p95 end-to-end, thời gian chờ và tỷ lệ 429 dưới tải N3. Gateway theo dõi độ trễ và fallback sang deployment thứ hai cùng geography, miễn là còn trong ngân sách thời gian còn lại.

### 3.3 Semantic layer & thay đổi trường/chỉ số

- Định nghĩa trong YAML (git) → CI kiểm tra với `INFORMATION_SCHEMA` của kho (cột tồn tại, kiểu dữ liệu, join key) → publish thành version bất biến (`2026.11.1`).
- Mỗi metric: `id`, `label`, `synonyms`, `definition` (văn bản hiển thị cho người dùng), `sql_expression`, `grain`, `allowed_dimensions`, `classification`, `llm_safe`, `aggregate_rules`, `owner`, `status: active|deprecated`, `replaced_by`.
- **Aggregate-aware routing:** compiler chọn bảng tổng hợp nhỏ nhất thỏa grain/dimension của intent, fallback về bảng fact.
- **Tương thích ngược:** tile lưu `metric_id` + `semantic_version`. Đổi tên → alias; xóa → `deprecated` + `replaced_by`; tile tham chiếu metric không còn → hiển thị "Chỉ số đã ngừng, đề xuất thay bằng …" thay vì lỗi.
- **Drift detection:** job hằng giờ so semantic model với schema kho; lệch → cảnh báo, metric liên quan tạm `unavailable` (fail-closed).

### 3.4 Phân quyền, chia sẻ, thu hồi ≤ 5 phút (F5, N5)

**Nguồn quyền:** nhóm Entra ID → bảng ánh xạ `group → {role, regions}` trong semantic/policy config. `Exec` = tất cả vùng; `RegionManager` = danh sách vùng theo nhóm.

**Thực thi phía server (mọi request):**
1. Xác thực JWT (issuer, audience, chữ ký). Token chỉ cho biết người gọi là *ai*; *được xem gì* thì lấy từ bước 2.
2. Entitlement Service trả `scope = {roles, regions, accountEnabled}` từ Redis, TTL 60s.
3. Query Service luôn chèn predicate `region IN (:allowed)` do compiler sinh (LLM không tham gia) và lấy giao với filter của intent. Nếu intent đòi vùng ngoài scope, vùng đó bị loại và kết quả mang banner "đã giới hạn theo quyền".
4. Defense-in-depth (nếu kho hỗ trợ): view RLS trong kho đọc `SESSION_CONTEXT('allowed_regions')` mà Query Service đặt cho mỗi phiên truy vấn.

**Đồng bộ thu hồi:**
- Microsoft Graph change notifications cho membership của các nhóm liên quan + delta query mỗi 2 phút (dự phòng khi mất notification) + theo dõi `accountEnabled`.
- Khi có thay đổi: cập nhật bảng entitlement và xóa ngay khóa entitlement trong Redis.
- Thời gian hiệu lực xấu nhất ≈ delta 2 phút + TTL 60s + lan truyền ≈ 3–4 phút < 5 phút.

**Chia sẻ dashboard:** thứ được chia sẻ là định nghĩa dashboard, không kèm dữ liệu. Khi mở dashboard, hệ thống (a) kiểm tra ACL hiện tại (share còn hiệu lực, người xem còn trong nhóm được chia sẻ), rồi (b) chạy từng tile với scope của người xem. Người xem không bao giờ "mượn" được quyền của người tạo.

**Cache và thu hồi:**
- Khóa result cache = `hash(sql_chuẩn_hóa, scope_hash, data_version)`. Quyền được kiểm tra trước khi đọc cache. Người bị thu hồi quyền có scope mới, tức là khóa khác, nên không đọc được kết quả cũ.
- Lịch sử chat không lưu kết quả; mở lại hội thoại = chạy lại intent theo quyền hiện tại.
- HTTP: `Cache-Control: private, no-store` cho API dữ liệu; Front Door không cache `/api/*`. Trang đang mở sẽ nhận `403` ở lần refresh/tile tiếp theo.

### 3.5 Mở lại dashboard đã lưu & độ mới (N4, N7)

> Sequence diagram: [diagrams/dashboard-reopen-flow.md](diagrams/dashboard-reopen-flow.md). Nội dung: ACL + scope người xem → 6 tile song song, cache hit/miss, single-flight, bulkhead.

- **Single-flight:** khi nhiều người mở cùng dashboard với cùng scope, chỉ 1 truy vấn/tile chạy. Các lượt còn lại chờ kết quả rồi đọc cache.
- **Bulkhead:** tối đa 16–32 truy vấn đồng thời tới kho (theo workload group được cấp phía KH); câu hỏi từ chat và lượt mở dashboard đã lưu xếp ở hai hàng riêng. Thời gian chờ của yêu cầu tạo dashboard và của câu hỏi văn bản được theo dõi riêng dưới tải N3.
- **Stream từng tile:** tile nào xong thì hiện trước; p95 đo tại lúc tile thứ 6 hiển thị.

**Độ mới ≤ 15 phút (data_version):**
1. Refresh Worker poll watermark của kho mỗi 1 phút (hoặc nhận sự kiện từ pipeline).
2. Khi watermark đổi, worker tạo `data_version` mới ở trạng thái *warming* và ghi job prewarm vào bảng `job` trong PostgreSQL (cùng transaction với bản ghi `data_version`). Job prewarm gồm top-N tile (theo lượt mở 7 ngày) × các scope đang hoạt động. Ví dụ 200 tile × 15 scope = 3.000 truy vấn ÷ 16 đồng thời × ~1s ≈ 3–4 phút.
3. Chuyển con trỏ `current_data_version` khi prewarm xong hoặc sau 10 phút, tùy điều nào đến trước. Trong lúc warming, hệ thống vẫn phục vụ version cũ và nhãn as-of vẫn ghi đúng thời điểm của version đó.
4. Độ trễ xấu nhất là 1 phút phát hiện + 10 phút, tức ≤ 11 phút < 15 phút. Cảnh báo nếu `now − as_of_watermark_switch > 12 phút`.

### 3.6 Độ đúng (N8)

- **Bộ câu hỏi chuẩn** (golden set, ~100–300 câu) lưu kèm intent kỳ vọng và tham chiếu tới báo cáo đối chiếu (giá trị, kỳ báo cáo, phạm vi). Bộ này có cả yêu cầu vẽ biểu đồ lẫn câu hỏi văn bản dùng cùng chỉ số, để kiểm tra luôn dạng trả lời.
- Ba mức kiểm tra:
  1. **Intent match** (mỗi PR thay đổi prompt/model/semantic model): intent sinh ra == intent kỳ vọng, gồm `response_kind`.
  2. **Value match** (hằng ngày, sau refresh, trên dữ liệu thật): giá trị, kỳ, phạm vi khớp báo cáo đối chiếu (dung sai làm tròn đã thống nhất).
  3. **Scope match:** chạy lại golden set dưới vai trò Exec và từng RegionManager mẫu; kết quả phải khác đúng như phạm vi quyền.
- Cổng phát hành: khớp dưới 100% thì không promote. Pin phiên bản model, temperature 0.
- Để giảm sai số từ gốc, LLM chỉ được chọn ID có trong catalog, còn công thức chỉ số nằm ở semantic layer (một định nghĩa dùng chung cho chat, dashboard, golden set).

## 4. Bảo mật hệ thống (N2)

| Yêu cầu | Biện pháp |
|---|---|
| Read-only với kho | Managed identity riêng của Query Service/Worker chỉ có `SELECT` trên schema view/aggregate đã thống nhất; không có quyền DDL/DML. Compiler chỉ sinh `SELECT`; thêm `statement timeout`, row limit, bộ phân tích SQL từ chối mọi câu không phải `SELECT`. |
| Kiểm tra quyền phía server | §3.4; frontend chỉ ẩn/hiện UI, không là nơi kiểm quyền. |
| Xử lý nội bộ, mạng riêng | Container Apps môi trường *internal* trong VNet; private access/private endpoint cho PostgreSQL, Redis, Key Vault, Storage, Azure OpenAI, kho; tắt public network access; ingress duy nhất là Front Door Premium qua Private Link; egress qua Azure Firewall/NAT, chỉ cho phép Entra/Graph và các endpoint cần thiết. |
| Mã hóa khi truyền | TLS 1.2+ end-to-end (Front Door → Container Apps → dịch vụ PaaS), Redis TLS-only, PostgreSQL `require_secure_transport=on` + client `sslmode=verify-full`. |
| Mã hóa khi lưu | PostgreSQL Flexible, Redis, Storage đều encryption at rest; CMK trong Key Vault nếu KH yêu cầu. |
| Không dùng dữ liệu để huấn luyện | Azure OpenAI không dùng dữ liệu khách hàng để huấn luyện; không fine-tune với dữ liệu KH; modified abuse monitoring; không lưu prompt. Ghi vào hợp đồng/DPA. |
| Prompt injection | LLM không có tool ghi, không sinh SQL; đầu ra bị ràng JSON Schema + validate với catalog; mọi ID lạ bị loại. |
| Bí mật | Managed identity khắp nơi, Key Vault cho phần còn lại; không connection string có mật khẩu. |

## 5. Vận hành, kiểm toán, phục hồi

### 5.1 Kiểm toán 90 ngày (N6)

- Sự kiện: `query.executed`, `dashboard.opened|shared|unshared|saved`, `access.denied`, `llm.call` (qua Gateway), `guard.decision`, `entitlement.changed`.
- Trường: `actor_oid`, `timestamp`, `action`, `resource_id`, `scope` (vùng, metric ID, khoảng thời gian), `decision` (allow/deny/partial + lý do), `data_version`, `trace_id`, `semantic_version`, hash của intent.
- **Không ghi:** giá trị kết quả, câu hỏi thô (chỉ lưu bản đã làm sạch nếu cần, hoặc hash), placeholder map.
- Đường đi: service → bảng `job` (queue `audit`, transactional outbox trong PostgreSQL) → audit worker → Logs Ingestion API → Log Analytics custom table (retention 90 ngày, RBAC theo bảng) + export Blob immutable (WORM) 90 ngày.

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
| Gateway từ chối payload không nhãn | > 0 (lỗi code, sev-1) |
| Độ trễ độ mới (now − watermark đã phục vụ) | > 12 phút |
| Độ trễ đồng bộ entitlement | > 3 phút |
| Golden set hằng ngày | < 100% |
| Availability synthetic (dashboard + chat) | theo SLO burn-rate |
| Hàng đợi `job`: số job `pending` lâu nhất / số job `dead` | > 5 phút / > 0 |

Health checks: liveness/readiness cho mỗi Container App; readiness phụ thuộc Redis/PostgreSQL nhưng không phụ thuộc Azure OpenAI, để dashboard vẫn chạy khi LLM lỗi.

### 5.3 Sẵn sàng 99,5% (N9)

- Mọi thành phần zone-redundant: Container Apps (≥ 2 replica/app trải nhiều zone), PostgreSQL Flexible với zone-redundant HA (standby đồng bộ ở zone khác, failover tự động ~1–2 phút, ước tính), Managed Redis ZR, Front Door (global). Hàng đợi nằm trong PostgreSQL nên hưởng cùng HA.
- **Suy giảm từng phần:** khi LLM lỗi, chat báo tạm không khả dụng còn dashboard và catalog vẫn chạy. Khi kho chậm, hệ thống phục vụ cache của version hiện tại và hiển thị rõ as-of.
- SLO đo riêng cho dashboard và chat; ngân sách lỗi 3h39m/tháng.

### 5.4 Phục hồi: RTO 2h, RPO 24h (N10)

| Kịch bản | Cách phục hồi | RTO / RPO |
|---|---|---|
| Deploy lỗi | Container Apps revision rollback (chuyển traffic) | phút / 0 |
| Hỏng dữ liệu dashboard (bug, xóa nhầm) | PostgreSQL PITR (restore ra server mới) về thời điểm trước sự cố (DB nhỏ < 10 GB) | < 1h / phút |
| Mất môi trường ứng dụng | IaC (OpenTofu) dựng lại + restore PostgreSQL + Redis rỗng (tự prewarm) | < 2h / phút |
| Thêm lớp an toàn cho RPO 24h | Export JSON dashboard hằng đêm ra Blob immutable (độc lập backup của PostgreSQL) | — / ≤ 24h |
| Mất cả region (ngoài phạm vi "sự cố ứng dụng") | Geo-restore PostgreSQL (bật geo-redundant backup) + IaC ở region cặp | best-effort; nếu KH cần cam kết thì thêm read replica cross-region và promote khi sự cố |

### 5.5 Triển khai

- CI: unit + contract test + Guard leak test (bộ câu hỏi chứa dữ liệu nhạy cảm/không xác định phải bị chặn 100%) + golden set intent match.
- CD: Container Apps revisions, canary 10% → 50% → 100% theo p95/lỗi, rollback tự động. Semantic model publish theo cùng pipeline (có version, rollback được).
- Trước go-live và sau mỗi thay đổi lớn, chạy k6 (kèm k6 browser, dưới dạng Container Apps Job trong VNet) để mô phỏng đợt 40 yêu cầu: 20 yêu cầu tạo dashboard và 20 câu hỏi văn bản gửi cùng lúc, chạy cả với cache lạnh lẫn cache ấm. Thời gian end-to-end tính từ lúc gửi đến lúc UI hiển thị đầy đủ trong trình duyệt. Mỗi nhóm đạt khi ít nhất 95% yêu cầu trả đúng dạng và hiển thị đầy đủ trong 15s; yêu cầu lỗi hoặc thiếu kết quả tính là chưa hoàn tất. p95 mở lại dashboard đã lưu đủ 6 tile được đo riêng.

## 6. Bước 4: Trade-off, rủi ro, hướng cải tiến

| Lựa chọn | Được | Mất / rủi ro | Giảm thiểu |
|---|---|---|---|
| LLM chỉ sinh intent, không viết SQL | An toàn, kiểm chứng được, đúng định nghĩa | Câu hỏi ngoài khả năng diễn đạt của DSL không trả lời được | Mở rộng DSL dần (top-N, so sánh kỳ, tỷ trọng); báo rõ "chưa hỗ trợ". |
| Diễn giải bằng template, không đưa kết quả cho LLM | Không rò rỉ | Lời văn kém tự nhiên/ít insight | Bổ sung template cho từng dạng số liệu được hỗ trợ. |
| Guard deny-by-default | Đáp ứng tuyệt đối N1 | Chặn nhầm (false positive) gây hỏi lại | Hỏi lại bằng UI chọn giá trị cục bộ; theo dõi tỷ lệ chặn; bổ sung allowlist. |
| Không có semantic layer thương mại (dbt SL/Cube/Power BI) | Toàn quyền kiểm soát luồng LLM, không phụ thuộc vendor | Tự xây compiler & bảo trì | Phạm vi DSL hẹp; có thể thay compiler bằng Cube/dbt SL sau, giữ intent. |
| Truy vấn trực tiếp kho + cache, không sao chép dữ liệu | Không thêm bản sao dữ liệu nhạy cảm; đơn giản | Phụ thuộc hiệu năng/concurrency của kho | Bảng tổng hợp (A4) + bulkhead; nếu load test fail thì dùng serving store riêng (Azure Data Explorer, hoặc 🟢 ClickHouse OSS chạy trên Azure) nạp bằng identity read-only. |
| Quyền từ cache TTL 60s | Nhanh, đạt ≤ 5 phút | Cửa sổ tối đa ~3–4 phút sau thu hồi | Đủ yêu cầu; có thể giảm TTL nếu KH muốn chặt hơn. |
| Một region zone-redundant | Chi phí & độ phức tạp vừa phải | Mất region thì vượt RTO 2h | Ghi rõ phạm vi; thêm failover group nếu KH yêu cầu. |
| Hàng đợi là bảng trong PostgreSQL thay vì Service Bus (v2) | Tiết kiệm ~680 USD/tháng; enqueue cùng transaction với dữ liệu; bớt một dịch vụ | Không có pub/sub fan-out; throughput giới hạn bởi DB; phải tự viết retry/dead-letter (hoặc dùng thư viện) | Tải ~1 job/giây, dư rất xa giới hạn; nếu cần fan-out hoặc > vài trăm job/giây thì quay lại Service Bus (code worker giữ interface `enqueue/dequeue`). |
| Giữ Azure cho WAF, LLM, Redis, Key Vault, Monitor dù có OSS (v2) | Không tự vận hành thành phần stateful hoặc trọng yếu bảo mật | Trả phí cao hơn bản OSS tự chạy | Điều kiện chuyển sang OSS đã ghi trong §2.6 (vd. hóa đơn token > 2 GPU VM, telemetry > 10 GB/ngày). |
| Không dùng Power BI Embedded | Không gửi kết quả cho Copilot, quyền và cache do ta kiểm soát | Tự làm phần dashboard UI | Dùng thư viện chart (ECharts/Vega-Lite); chart spec do ứng dụng sinh. |

**Hướng cải tiến:** mở rộng DSL (so sánh kỳ, phân rã đóng góp), verified queries do người dùng đề xuất và được duyệt, export dashboard PDF/subscription email (đi qua cùng kiểm tra quyền), hỗ trợ thêm ngôn ngữ, semantic search trên catalog khi số metric lớn.

**Câu hỏi mở cho khách hàng:** loại kho và khả năng tạo bảng tổng hợp/watermark (A1, A3, A4); danh sách quy tắc phân loại và ai sở hữu (A6); nguồn ánh xạ vùng–người dùng (A5); tổng số người dùng/vùng (A2), số biểu đồ và truy vấn trên mỗi yêu cầu tạo dashboard (A7); định dạng báo cáo đối chiếu cho golden set; yêu cầu data residency (chọn region Azure/Data Zone).

## 7. Ma trận truy vết yêu cầu → thiết kế

| Yêu cầu | Đáp ứng tại |
|---|---|
| F1 hỏi tiếng Anh, hỏi tiếp | §3.2 (intent + patch) |
| F2 dashboard trực tiếp hoặc văn bản + định nghĩa, filter, as-of | §2.4 kết quả API và `meta`, §3.2 chọn dạng trả lời |
| F3 đa nghĩa, thiếu dữ liệu | §3.2 |
| F4 lưu dashboard vừa tạo, mở lại và chia sẻ | §2.4–2.5, §3.4 |
| F5 quyền theo vai trò/vùng, quyền hiện tại người xem | §3.4 |
| F6 Entra ID | §2.3, §3.4 |
| Nền tảng: triển khai trên Azure, chọn và giải thích dịch vụ | §2.3, §2.6 (Azure là nền; OSS chạy trên Azure khi rẻ hơn mà giữ NFR) |
| N1 dữ liệu tới LLM | §3.1 |
| N2 bảo mật hệ thống | §4 |
| N3/N4 20 tạo dashboard + 20 câu văn bản đồng thời, p95 theo từng luồng | §1.4 ước lượng, §3.2 ngân sách, §3.5 mở lại dashboard, §5.5 load test |
| N5 thu hồi ≤ 5 phút | §3.4 |
| N6 kiểm toán 90 ngày | §5.1 |
| N7 độ mới ≤ 15 phút | §3.5 |
| N8 độ đúng | §3.6 |
| N9 99,5% | §5.3 |
| N10 RTO 2h / RPO 24h | §5.4 |

## 8. Tự đánh giá theo Quick Diagnostic (system-design)

| Tiêu chí | Đạt? | Ở đâu |
|---|---|---|
| Yêu cầu chức năng & phi chức năng được liệt kê | ✅ | §1.1–1.3 |
| Có ước lượng QPS & lưu trữ | ✅ | §1.4 |
| Mọi thành phần có dự phòng | ✅ | §5.3 (zone-redundant; region là trade-off có ghi rõ) |
| Chiến lược scale cơ sở dữ liệu | ✅ | App DB: scale dọc (nhỏ); kho: bảng tổng hợp + bulkhead + phương án serving store (§6) |
| Cache cho đường đọc nhiều | ✅ | §3.5 |
| Đường bất đồng bộ dùng hàng đợi | ✅ | Prewarm, audit, sự kiện quyền qua bảng `job` trong PostgreSQL (v2; v1 dùng Service Bus) |
| Kế hoạch giám sát & cảnh báo | ✅ | §5.2 |
| Chiến lược triển khai | ✅ | §5.5 |

**Điểm: 8/8 → 10/10.** Rubric không tính hai rủi ro còn lại, nhưng phải xử lý chúng trước khi cam kết số liệu: các giả định A1–A7 chưa được khách hàng xác nhận, và các con số độ trễ ở §1.4/§3.2 mới là ước lượng, cần load test trên kho thật để chứng minh.
