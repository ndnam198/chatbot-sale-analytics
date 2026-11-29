# Luồng mở lại dashboard đã lưu

> Thuộc [§3.5](../system-design.md#35-mở-lại-dashboard-đã-lưu--độ-mới-n4-n7) trong [`system-design.md`](../system-design.md).
>
> Bản vẽ tay: [dashboard-reopen-flow.html](dashboard-reopen-flow.html) (mở bằng trình duyệt). Khối Mermaid dưới đây là nguồn nội dung; sửa sơ đồ thì sửa cả hai file.

```mermaid
sequenceDiagram
  autonumber
  participant B as Browser
  participant D as Dashboard Service
  participant Q as Query Service
  participant R as Redis
  participant DW as Kho

  B->>D: open dashboard
  D->>D: ACL + scope người xem
  D-->>B: layout (6 tile placeholder)
  par 6 tile song song (SSE)
    D->>Q: tile i (intent, scope)
    Q->>R: GET key(sql, scope, version)
    alt hit
      R-->>Q: result
    else miss
      Q->>R: SETNX lock (single-flight)
      Q->>DW: SELECT (bulkhead ≤ 32 đồng thời, timeout 6s)
      Q->>R: SET result (TTL 2h)
    end
    Q-->>B: tile i + meta
  end
```
