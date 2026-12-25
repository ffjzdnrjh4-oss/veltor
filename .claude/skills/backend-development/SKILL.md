---
name: backend-development
description: Implement maintainable server-side workflows for VELTOR.
---
# Backend Development

Inspect the current stack, runtime, database, and deployment assumptions before coding. Define domain boundaries, input validation, authorization, transactional behaviour, audit events, idempotency, rate limits, and error contracts. Keep external banking and bureau integrations mocked until explicitly approved. Never log secrets or raw personal documents. Add tests for permission failures, invalid input, retries, and partial failures.
