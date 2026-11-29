# Sơ đồ kiến trúc tổng thể — v2 (OSS trên nền Azure)

> Thuộc [§2.2 Sơ đồ](../system-design.md#22-sơ-đồ) trong [`system-design.md`](../system-design.md). Lý do từng lựa chọn Azure/OSS: [§2.6](../system-design.md#26-azure-hay-mã-nguồn-mở-rà-soát-chi-phí-v2). Bản trước để so sánh: [architecture-overview.md](architecture-overview.md) (v1).
>
> **v2 là kiến trúc hiện hành.** Azure vẫn là nền: mạng (VNet, Private Link), identity (Entra ID, Managed Identity), compute (Container Apps) và phần cứng. Thành phần OSS (tô xanh) đều chạy trên Azure — hoặc là dịch vụ Azure managed chạy engine OSS (PostgreSQL Flexible Server), hoặc là thư viện/container chạy trong Container Apps.
>
> Thay đổi so với v1:
> - Azure SQL Database → **Azure Database for PostgreSQL Flexible Server** (engine OSS, Azure vận hành).
> - Service Bus Premium → **hàng đợi job là bảng trong chính PostgreSQL** (`FOR UPDATE SKIP LOCKED`, transactional outbox).
> - Microsoft Purview → **nhãn phân loại khai báo trong semantic YAML (git)**; Purview chỉ là nguồn import tùy chọn nếu khách hàng đã có.
> - Sensitivity Guard ghi rõ dùng **Microsoft Presidio (OSS)** — v1 đã dùng, nay hiển thị trên sơ đồ.
> - Không vẽ (không phải runtime): kiểm thử tải **k6** chạy dưới dạng Container Apps Job trong VNet; IaC **OpenTofu/Terraform**.
>
> 🖼 Bản vẽ: **[architecture-overview-v2.html](architecture-overview-v2.html)** (mở bằng trình duyệt). Khối Mermaid dưới đây vẫn là nguồn nội dung; khi sửa thì sửa cả hai.

```mermaid
flowchart LR
  U["Người dùng (trình duyệt, MSAL)"] -->|HTTPS + Entra token| AFD["Azure Front Door Premium + WAF<br/><i>CDN, load balancer toàn cầu và web application firewall</i>"]
  AFD -->|"Private Link<br/><i>kết nối mạng riêng, không qua internet</i>"| CAE

  subgraph VNET["VNet ứng dụng (không public endpoint)<br/><i>mạng riêng ảo, tách biệt khỏi internet</i>"]
    subgraph CAE["Azure Container Apps (internal, zone-redundant)<br/><i>serverless container platform, tự động scale theo tải (KEDA)</i>"]
      WEB["Web/BFF API"]
      CHAT["Chat Orchestrator"]
      GUARD["Sensitivity Guard<br/>(Microsoft Presidio — OSS)"]
      LLMGW["LLM Gateway<br/>(OpenAI-compatible, đổi provider bằng cấu hình)"]
      SEM["Semantic Layer"]
      QRY["Query Service<br/>(compiler + RLS + cache)"]
      AUTHZ["Entitlement Service"]
      DASH["Dashboard Service"]
      WRK["Refresh / Prewarm / Audit Workers<br/>(KEDA postgresql scaler)"]
    end
    PG[("Azure Database for PostgreSQL<br/>Flexible Server (zone-redundant HA)<br/>app metadata + bảng job queue + audit outbox<br/><i>relational database, engine mã nguồn mở</i>")]
    REDIS[("Azure Managed Redis<br/>result + entitlement cache<br/><i>managed in-memory key-value cache</i>")]
    KV["Key Vault<br/><i>secret manager: lưu secret, key, certificate</i>"]
    AOAI["Azure OpenAI<br/>(private endpoint)<br/><i>LLM inference API do cloud host</i>"]
  end

  GIT["Semantic YAML trong git<br/>(metric, dimension, nhãn phân loại)<br/><i>config-as-code, review qua PR + CI</i>"]
  PV["Microsoft Purview (tùy chọn)<br/><i>chỉ import nhãn nếu KH đã có</i>"]
  DW[("Kho dữ liệu KH<br/>read-only, private endpoint<br/><i>data warehouse phân tích (OLAP)</i>")]
  ENTRA["Entra ID / Microsoft Graph<br/><i>identity provider (SSO, OIDC) và directory API</i>"]
  MON["Azure Monitor: App Insights (OpenTelemetry)<br/>+ Log Analytics (audit 90 ngày) + Blob immutable<br/><i>APM, tracing và log storage có query</i>"]

  WEB --> CHAT & DASH & AUTHZ
  CHAT -->|text theo template hoặc dashboard mới| WEB
  CHAT --> GUARD --> LLMGW --> AOAI
  CHAT --> SEM
  CHAT --> QRY
  DASH --> QRY
  QRY --> AUTHZ
  QRY --> REDIS
  QRY -->|SELECT only| DW
  AUTHZ --> REDIS
  AUTHZ -.->|delta + change notifications| ENTRA
  SEM -.->|nạp version đã publish| GIT
  PV -.->|import nhãn, tùy chọn| GIT
  DASH --> PG
  CHAT --> PG
  WRK -->|poll watermark| DW
  WRK -->|"enqueue / dequeue (SKIP LOCKED)"| PG
  WRK --> QRY
  WRK -.->|audit outbox → Logs Ingestion| MON
  CAE -.-> MON
  CAE -.-> KV

  classDef oss fill:#e6f2ed,stroke:#2a7f62,color:#1d3b30
  class GUARD,PG,GIT oss
```

**Chú thích:** nút tô xanh = thành phần mã nguồn mở (engine OSS do Azure vận hành, hoặc thư viện/container OSS chạy trên Container Apps). Các nút còn lại là dịch vụ Azure được giữ lại vì OSS không rẻ hơn đáng kể hoặc làm tăng rủi ro vận hành/bảo mật — xem §2.6.
