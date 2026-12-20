# Document retrieval pipeline

```mermaid
flowchart LR
    FILE[Original document] --> TEXT[Extract text]
    TEXT --> CHUNK[Chunk and attach metadata]
    CHUNK --> EMBED[Create embeddings]
    EMBED --> INDEX[(Search index)]
    Q[Question] --> RET[Retrieve relevant chunks]
    INDEX --> RET
    RET --> LLM[Model with context]
    LLM --> ANSWER[Answer and sources]
    FILE -. Original source .-> ANSWER
```

Preserve the original and map each generated answer to its evidence where possible.
