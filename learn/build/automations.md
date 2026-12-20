# Automation and reliability

Use a deterministic workflow for repeatable steps and AI for bounded interpretation where needed. For example: a scheduled job reads authorized messages, extracts proposed follow-ups, checks for duplicates and asks for review.

Design checklist:
- Trigger and time zone are explicit.
- Inputs and outputs are validated.
- Workflow versions and run results are recorded.
- Retries cannot duplicate external effects.
- Timeouts, cancellation and failure states are visible.
- Sensitive data is separated from general logs.
- Consequential writes require the appropriate permission and approval.

Test missing input, duplicate events, unavailable model, rejected approval and partial failure. Record actual outcomes before expanding autonomy.

See [workflow diagram](../../diagrams/ai-workflow.md).
