---
name: senior-software-engineering
description: Apply production-grade software engineering practices to VELTOR changes, especially architecture, maintainability, reliability, and secure financial workflows.
---

# Senior Software Engineering

## Workflow
1. Inspect the repository, current architecture, conventions, tests, and recent changes before editing.
2. Restate the requested behavior and identify affected modules, data flows, trust boundaries, and failure modes.
3. Prefer the smallest coherent change. Avoid speculative abstractions and broad rewrites.
4. Define contracts, invariants, error semantics, and observability before implementation.
5. Implement typed boundaries, explicit validation, deterministic business logic, and dependency injection where useful.
6. Add tests for expected behavior, edge cases, authorization, and failure paths.
7. Run relevant tests, type checks, lint, and build. Report commands and actual outcomes.

## Engineering standards
- Keep domain logic independent of UI, transport, and vendor SDKs.
- Use explicit types; avoid `any`, unsafe casts, hidden global state, and swallowed exceptions.
- Validate all untrusted input at system boundaries. Encode output for its destination.
- Make state transitions explicit and auditable. Use transactions for multi-record invariants.
- Design idempotent operations for retries and asynchronous processing.
- Add timeouts, bounded retries with backoff, cancellation, and resource limits to external calls.
- Never log secrets, credentials, full identity documents, or unnecessary personal data.
- Preserve backwards compatibility unless a breaking change is explicitly approved.

## VELTOR constraints
- Use synthetic data in the beta. Do not connect production institutions or live applicant data without explicit approval.
- AI is decision support for trained reviewers, never an autonomous financing approval or rejection engine.
- Separate verified facts, applicant claims, model hypotheses, and unknowns.
- Do not infer protected or sensitive traits or use proxies for them.
- Do not claim Shariah certification or legal compliance without documented approval.

## Completion gate
State files changed, behavior changed, tests run, unresolved risks, and any assumptions. Never claim a check passed unless it was run and observed.