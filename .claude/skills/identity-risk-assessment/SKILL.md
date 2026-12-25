---
name: identity-risk-assessment
description: Assess document and identity-data consistency using authorized evidence, with explicit uncertainty and human review.
---

# Identity Risk Assessment

## Process
1. Confirm the document type, issuing jurisdiction, permitted verification method, and authorization.
2. Extract only necessary fields; retain extraction confidence and page/region references.
3. Validate format and internal consistency without assuming that formatting proves authenticity.
4. Compare fields against authorized, authoritative sources where available.
5. Detect altered-looking regions or inconsistencies as review indicators, not proof of fraud.
6. Compare records with conservative entity-resolution thresholds.
7. Route low-quality images, conflicting data, and uncertain matches to a trained reviewer.

## Safeguards
- Never attempt access to restricted government or commercial databases without explicit lawful access.
- Never infer identity from facial recognition or biometric matching unless separately approved, legally reviewed, and explicitly in scope.
- Do not retain full document images when extracted fields and a short retention period suffice.
- Redact document numbers and personal data from logs and screenshots.

## Report
List each checked field, source, result, confidence limitations, and unresolved discrepancy. Use "unable to verify" rather than "fraudulent" when evidence is inconclusive.