# Luồng câu hỏi chat: hỏi tiếp, đa nghĩa, thiếu dữ liệu

> Thuộc [§3.2](../system-design.md#32-luồng-câu-hỏi-hỏi-tiếp-đa-nghĩa-thiếu-dữ-liệu-f1f3-n4) trong [`system-design.md`](../system-design.md).
>
> Bản vẽ tay: [chat-question-flow.html](chat-question-flow.html) (mở bằng trình duyệt). Khối Mermaid dưới đây là nguồn nội dung; sửa sơ đồ thì sửa cả hai file.

```mermaid
sequenceDiagram
  autonumber
  participant B as Browser
  participant API as Web/BFF
  participant O as Chat Orchestrator
  participant G as Sensitivity Guard
  participant L as LLM Gateway → Azure OpenAI
  participant S as Semantic Layer
  participant Q as Query Service
  participant E as Entitlement
  participant DW as Kho dữ liệu

  B->>API: question (SSE)
  API->>E: scope(user) [cache ≤60s]
  API->>O: question, conversation, scope
  O->>S: catalog con liên quan (llm_safe)
  O->>G: sanitize(question, prev intent)
  G-->>O: SafeContent + placeholder map (local)
  O->>L: prompt(SafeContent) → Query Intent JSON (structured output)
  L-->>O: intent | clarification
  O->>S: validate intent (metric tồn tại, join hợp lệ, coverage thời gian)
  alt đa nghĩa / thiếu dữ liệu
    O-->>B: lựa chọn / thông báo thiếu dữ liệu
  else hợp lệ
    O->>Q: execute(intent, placeholder map, scope)
    Q->>E: kiểm tra quyền + chèn predicate vùng
    Q->>Q: cache lookup (sql, scope, data_version)
    Q->>DW: SELECT (nếu miss, single-flight)
    Q-->>O: result + meta (definition, filters, as-of)
    alt Cần biểu đồ
      O-->>API: result dashboard (tile + chart spec + dữ liệu + meta)
      API-->>B: hiển thị ngay dashboard
    else Tra cứu hoặc giải thích số liệu
      O-->>API: result text (văn bản từ template + meta)
      API-->>B: hiển thị câu trả lời văn bản
    end
  end
```
