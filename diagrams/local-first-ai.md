# Local-first AI

```mermaid
flowchart TD
    UI[Desktop or mobile interface] --> APP[AI application]
    APP --> POLICY[Data handling and tool policy]
    POLICY --> LOCAL[Local inference]
    POLICY --> SEARCH[Local retrieval]
    SEARCH --> DATA[(Local documents and index)]
    POLICY -->|Optional approved request| CLOUD[Cloud provider]
    LOCAL --> APP
```

Local-first architecture can keep designated data and inference on user-controlled infrastructure. Verify the actual handling of every optional external service.
