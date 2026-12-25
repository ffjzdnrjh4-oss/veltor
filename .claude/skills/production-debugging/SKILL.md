---
name: production-debugging
description: Diagnose bugs and reliability incidents systematically, finding root causes before proposing changes.
---

# Production Debugging

## Required sequence
1. Define the observable symptom, impact, scope, first known occurrence, and reproducibility.
2. Preserve evidence: exact error, stack trace, request/correlation ID, relevant timestamps, deployment/version, and sanitized logs.
3. Trace the failing request across UI, API, service, queue, and database boundaries.
4. Compare a failing case with a known-good case. Check recent code, configuration, schema, and dependency changes.
5. State one falsifiable root-cause hypothesis and the evidence supporting it.
6. Design the smallest safe experiment. Change one variable at a time.
7. Reproduce with a regression test, implement the root-cause fix, and rerun relevant suites.
8. Add monitoring or structured diagnostics that would detect recurrence.

## Safety
- Never print secrets, access tokens, raw identity documents, or full applicant records.
- Use synthetic or redacted fixtures when reproducing financial workflows.
- Do not run destructive commands, production migrations, or live data mutations without explicit authorization.
- Do not hide uncertainty: distinguish confirmed cause from plausible explanation.

## Incident report
Include impact, timeline, evidence, root cause, fix, verification, residual risk, and prevention. Do not say "resolved" until verification is complete.

## Method source
Adapted from the root-cause-first debugging workflow in obra/superpowers: https://github.com/obra/superpowers/tree/main/skills/systematic-debugging