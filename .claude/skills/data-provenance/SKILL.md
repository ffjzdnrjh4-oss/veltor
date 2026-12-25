---
name: data-provenance
description: Preserve lineage and auditability for every data point, claim, transformation, and model-generated summary in VELTOR.
---

# Data Provenance

## Required lineage
Every research finding must retain:
- stable finding ID and subject/entity linkage status;
- source ID, canonical URL, publisher, title, and source type;
- publication/event date when known and retrieval timestamp;
- exact excerpt, page/record locator, or structured field path;
- collection method and authorization/source category;
- transformations, normalization, extraction model/version, and human edits;
- verification status, contradictions, and reviewer decision.

## Data handling
- Preserve original values separately from normalized values.
- Never overwrite source evidence with a paraphrase.
- Record corrections as new versions with actor and timestamp.
- Track source dependencies so copied reports are not counted as independent corroboration.
- Apply retention, deletion, and access policies to both raw evidence and derived data.
- Mask personal data in logs and telemetry.

## Audit
Make it possible to reconstruct why a finding appeared in a report and who reviewed it. Log access to sensitive evidence. Prevent silent changes to completed reports.

## Output contract
If lineage is missing, mark the finding unverified or omit it from consequential conclusions. Never fabricate a source, timestamp, excerpt, or verification event.