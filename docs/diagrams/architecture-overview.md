# Sơ đồ kiến trúc tổng thể

> Thuộc [§2.2 Sơ đồ](../system-design.md#22-sơ-đồ) trong [`system-design.md`](../system-design.md). Giải thích dịch vụ: [§2.3](../system-design.md#23-dịch-vụ-azure-được-chọn-và-lý-do).
>
> Dòng in nghiêng dưới mỗi thành phần Azure là khái niệm chung của ngành phần mềm, không gắn với tên riêng của nhà cung cấp.
>
> 🖼 Bản vẽ: **[architecture-overview.html](architecture-overview.html)** (mở bằng trình duyệt). Khối Mermaid dưới đây vẫn là nguồn nội dung; khi sửa thì sửa cả hai.

```mermaid
flowchart LR
  U["Người dùng (trình duyệt, MSAL)"] -->|HTTPS + Entra token| AFD["Azure Front Door Premium + WAF<br/><i>CDN, load balancer toàn cầu và web application firewall</i>"]
  AFD -->|"Private Link<br/><i>kết nối mạng riêng, không qua internet</i>"| CAE

  subgraph VNET["VNet ứng dụng (không public endpoint)<br/><i>mạng riêng ảo, tách biệt khỏi internet</i>"]
    subgraph CAE["Azure Container Apps (internal, zone-redundant)<br/><i>serverless container platform, tự động scale theo tải</i>"]
      WEB["Web/BFF API"]
      CHAT["Chat Orchestrator"]
      GUARD["Sensitivity Guard"]
      LLMGW["LLM Gateway"]
      SEM["Semantic Layer"]
      QRY["Query Service<br/>(compiler + RLS + cache)"]
      AUTHZ["Entitlement Service"]
      DASH["Dashboard Service"]
      WRK["Refresh / Prewarm Workers"]
    end
    SQL[("Azure SQL DB<br/>app metadata<br/><i>managed relational database (SQL)</i>")]
    REDIS[("Azure Managed Redis<br/>result + entitlement cache<br/><i>managed in-memory key-value cache</i>")]
    SB[["Service Bus Premium<br/><i>managed message queue / message broker</i>"]]
    KV["Key Vault<br/><i>secret manager: lưu secret, key, certificate</i>"]
    AOAI["Azure OpenAI<br/>(private endpoint)<br/><i>LLM inference API do cloud host</i>"]
  end

  DW[("Kho dữ liệu KH<br/>read-only, private endpoint<br/><i>data warehouse phân tích (OLAP)</i>")]
  ENTRA["Entra ID / Microsoft Graph<br/><i>identity provider (SSO, OIDC) và directory API</i>"]
  PV["Microsoft Purview<br/>(nhãn phân loại)<br/><i>data catalog và quản lý phân loại dữ liệu</i>"]
  MON["Azure Monitor: App Insights<br/>+ Log Analytics (audit 90 ngày)<br/><i>APM, tracing và log storage có query</i>"]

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
  SEM -.->|import nhãn| PV
  DASH --> SQL
  CHAT --> SQL
  WRK -->|poll watermark| DW
  WRK --> SB --> WRK
  WRK --> QRY
  CAE -.-> MON
  CAE -.-> KV
```
