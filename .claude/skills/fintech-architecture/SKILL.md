---
name: fintech-architecture
description: Design and review secure, maintainable architecture for the VELTOR fintech application.
---
# Fintech Architecture

Use for system design, data models, APIs, and architecture reviews.

- Prefer modular boundaries and explicit contracts.
- Separate presentation, workflows, domain logic, and infrastructure.
- Keep external integrations behind adapters; use mocks in the prototype.
- Enforce authorization server-side and deny by default.
- Audit sensitive reads, changes, exports, and reviewer decisions.
- Make background work observable, retry-safe, and idempotent where appropriate.
- Avoid retaining raw identity documents without a documented need and retention policy.

For each proposal describe components, data flow, trust boundaries, authentication, authorization, data classification, retention, deletion, failure handling, observability, threats, mitigations, and tests. Do not introduce frameworks or services without checking the existing stack and explaining trade-offs.
