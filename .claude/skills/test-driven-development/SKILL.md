---
name: test-driven-development
description: Implement VELTOR features and bug fixes using a verified red-green-refactor loop.
---

# Test-Driven Development

## Red-Green-Refactor
1. Write one focused test that describes the required behavior.
2. Run it and confirm it fails for the expected reason, not because of a test setup error.
3. Implement the smallest change that makes it pass.
4. Run the test again and confirm it passes.
5. Refactor while keeping tests green.
6. Run the broader relevant suite, type checks, lint, and build.

## Test quality
- Assert externally observable behavior, not implementation details.
- Cover boundaries, invalid input, authorization failures, retries, concurrency, and partial failure where relevant.
- Prefer real domain logic; mock only external boundaries or nondeterministic systems.
- Use deterministic clocks, IDs, and synthetic fixtures.
- Add regression tests for every fixed defect.

## VELTOR-critical cases
Test tenant isolation, role-based access, audit logging, data minimization, source attribution, uncertain identity matches, and the rule that AI cannot make final financing decisions.
Never use real applicant documents or production records in tests.

## Practicality
For exploratory prototypes or generated scaffolding, ask before applying strict test-first deletion rules. Do not delete user work merely to enforce a methodology.

## Method source
Adapted from obra/superpowers: https://github.com/obra/superpowers/tree/main/skills/test-driven-development