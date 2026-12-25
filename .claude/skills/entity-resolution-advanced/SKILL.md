---
name: entity-resolution-advanced
description: Determine whether records from multiple sources refer to the same person or organization while controlling false matches and documenting uncertainty.
---

# Entity Resolution Advanced

## Matching procedure
1. Normalize names, transliterations, date formats, and organization suffixes without discarding original values.
2. Separate exact identifiers from weak attributes. Use sensitive identifiers only when lawfully provided and strictly necessary.
3. Compare multiple independent attributes and source context.
4. Detect collisions, shared names, aliases, stale records, transliteration variants, and data-entry errors.
5. Use deterministic rules for high-assurance identifiers; use probabilistic matching only with documented features and validated thresholds.
6. Calibrate thresholds against representative, lawful, de-identified data. Measure false-positive and false-negative rates.
7. Route ambiguous or consequential matches to human review.

## Prohibited shortcuts
- Never link records by name alone.
- Do not use protected traits or proxies as matching features.
- Do not infer identity from social connections or geographic proximity.
- Do not merge records irreversibly based only on model-generated similarity.

## Result schema
Return candidate entity IDs, matched and conflicting attributes, source references, method/version, calibrated score if available, threshold, and review status. Keep "unresolved" as a valid result.

## VELTOR
A false identity match can create serious financial harm. Prefer abstention over an unsupported match.