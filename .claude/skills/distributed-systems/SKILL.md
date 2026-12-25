---
name: distributed-systems
description: Build reliable asynchronous and multi-service workflows for VELTOR using explicit delivery, consistency, retry, and failure semantics.
---

# Distributed Systems

## Design process
1. Draw service boundaries and identify ownership of each datum.
2. Specify API/event contracts, ordering requirements, idempotency keys, and consistency guarantees.
3. Define timeout budgets, retry policy, backoff, jitter, cancellation, and dead-letter handling.
4. Model duplicate delivery, delayed events, partial failure, race conditions, and replay.
5. Add correlation IDs and trace context across service boundaries.
6. Define backpressure, concurrency limits, queue retention, and recovery procedures.
7. Test failure scenarios with deterministic simulations.

## Reliability rules
- Assume messages can be duplicated, delayed, reordered, or lost.
- Make handlers idempotent; use transactional outbox/inbox patterns when needed.
- Avoid unbounded retries and retry storms.
- Do not claim exactly-once delivery unless the system actually provides it end-to-end.
- Use explicit state machines for long-running research jobs.
- Persist progress and checkpoints so interrupted research can resume safely.
- Bound external browsing, API calls, tokens, time, and storage per task.

## VELTOR
Research jobs must be auditable and cancellable. Preserve source provenance and distinguish partial results from completed investigations. Never let a retry trigger an unintended financing decision.