---
name: database-performance-engineering
description: Design and optimize VELTOR data models, queries, indexes, transactions, and migrations without compromising correctness or privacy.
---

# Database Performance Engineering

## Inspect before optimizing
- Identify the actual slow query or workload using traces, query plans, and representative synthetic data.
- Record baseline latency, throughput, row counts, and resource use.
- Inspect schema, indexes, cardinality, constraints, and access patterns before proposing changes.
- Optimize measured bottlenecks, not guessed ones.

## Design rules
- Model tenant ownership explicitly and enforce it in every access path.
- Use least-privilege database roles and parameterized queries.
- Add constraints for invariants; do not rely only on application validation.
- Use transactions for related writes and define isolation expectations.
- Design indexes from real filter, join, and sort patterns; account for write amplification.
- Paginate large result sets with stable ordering; prefer cursor pagination for deep pages.
- Avoid N+1 access, unbounded scans, and loading full documents when metadata suffices.
- Store sensitive data only when necessary, with explicit retention and deletion policies.

## Migrations
- Make migrations reversible where feasible and safe for rolling deploys.
- Separate expand and contract steps for schema changes that span application versions.
- Never run a production migration or destructive operation without explicit approval.
- Test migrations on synthetic snapshots and verify rollback/forward paths.

## Deliverables
Provide query plan evidence, before/after measurements, index rationale, migration risk, and test results.