---
name: privacy-compliance-engineering
description: Translate privacy and data-protection requirements into concrete VELTOR engineering controls, with jurisdiction-specific legal review.
---

# Privacy Compliance Engineering

## Start with data mapping
- Identify data subjects, data categories, source, purpose, lawful basis, recipients, processors, transfers, retention, and deletion path.
- Distinguish public availability from lawful permission to collect and reuse.
- Document necessity and proportionality for each field and research source.
- Minimize identifiers passed to subagents, logs, analytics, and third parties.

## Technical controls
- Enforce tenant isolation and least-privilege access.
- Encrypt data in transit and at rest using maintained platform controls.
- Use secrets management; never hardcode credentials.
- Mask or tokenize identifiers in logs and telemetry.
- Define retention and deletion for raw sources, extracted fields, derived features, caches, and backups.
- Record access and consequential changes in tamper-evident audit logs.
- Provide data-subject correction and review workflows where required.
- Review cross-border transfers and subprocessors before enabling integrations.

## Governance
Do not claim legal compliance from technical controls alone. Identify the applicable jurisdictions and escalate legal interpretations, DPIAs, and transfer assessments to qualified counsel and the institution's DPO/compliance team.

## VELTOR constraints
Keep beta data synthetic. No production connectors, real applicant records, or expanded collection without explicit approval and documented review.