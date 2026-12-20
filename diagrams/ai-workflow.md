# Human-reviewed workflow

```mermaid
flowchart TD
    TRIGGER[Trigger] --> INPUT[Read authorized input]
    INPUT --> AI[AI interpretation]
    AI --> VALIDATE[Validate and detect duplicates]
    VALIDATE --> PASS{Ready for review?}
    PASS -->|No| STOP[Clarify or stop]
    PASS -->|Yes| APPROVAL{Approval}
    APPROVAL -->|Rejected| STOP
    APPROVAL -->|Approved| ACTION[Authorized action]
    ACTION --> VERIFY[Read back and record result]
```
