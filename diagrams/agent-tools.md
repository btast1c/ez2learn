# Agent tool execution

```mermaid
flowchart LR
    REQUEST[User request] --> AGENT[Model and agent state]
    AGENT --> SEARCH[Search authorized records]
    SEARCH --> DECISION{Target clear?}
    DECISION -->|No| ASK[Ask user]
    DECISION -->|Yes| WRITE[Validated authorized update]
    WRITE --> VERIFY[Verify result]
    VERIFY --> REPORT[Report actual outcome]
```
