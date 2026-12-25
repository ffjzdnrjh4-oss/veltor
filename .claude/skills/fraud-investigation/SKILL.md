---
name: fraud-investigation
description: Investigate specific, evidence-based fraud indicators in authorized application and transaction data while avoiding false accusations.
---

# Fraud Investigation

## Scope
Investigate defined indicators relevant to the financing application. Do not conduct open-ended personal surveillance or build a character profile.

## Method
- Define the suspected mechanism and observable evidence before searching.
- Verify records, dates, amounts, entities, and identity links.
- Look for benign explanations, data errors, shared accounts, legitimate business relationships, and stale records.
- Correlate indicators only when each has independent evidentiary support.
- Separate anomaly detection from proof of intent.
- Record the source, rule/model version, threshold, and reviewer disposition.
- Test detection logic for false positives across representative and fair datasets.

## Language
Use "indicator", "anomaly", or "requires review"; do not label a person a fraudster based on model output. Allegations are not findings of guilt.

## VELTOR decision boundary
Do not autonomously block, reject, report, or penalize an applicant. Escalate evidence and uncertainty to an authorized human reviewer. Do not use protected characteristics or proxies.