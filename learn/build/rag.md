# Retrieval-augmented generation (RAG)

RAG retrieves relevant material at query time and supplies it to a model as context. Embeddings map content into numeric representations used to find related information. They are not the original document or a guarantee of correct retrieval.

## Ingestion

1. Preserve the original file and record its source.
2. Extract text and split it into meaningful chunks.
3. Generate embeddings and attach source metadata to each chunk.
4. Index chunks for retrieval; track changes and deleted records.

## Query

Embed a question, retrieve and optionally rerank candidate chunks, then ask the model to answer from the relevant material. Return source references and explicitly abstain when evidence is missing.

**Exercise:** index the synthetic documents in [exercises](../../exercises/README.md). Test a known answer and a deliberately unanswerable question. Review the retrieved chunks, not only the final answer.

[Visualize the pipeline](../../diagrams/rag-pipeline.md).
