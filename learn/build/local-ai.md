# Local AI and cloud AI

Local inference runs on hardware you control. Cloud inference delegates computation to a remote service. Neither choice automatically makes an application reliable or secure.

Design a local-first pipeline with explicit boundaries:
- Local model endpoint for approved inference.
- Local document storage and embedding index.
- Application layer to validate requests and return source references.
- Optional cloud providers selected deliberately, with only approved data.

Account for model memory, hardware capacity, electricity, maintenance, backups and network security. Local inference can avoid per-request cloud model fees, but it is not universally cost-free.

See [architecture diagram](../../diagrams/local-first-ai.md) and [JADA showcase](../../projects/jada.md).
