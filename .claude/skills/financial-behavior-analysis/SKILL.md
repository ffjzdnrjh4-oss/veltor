---
name: financial-behavior-analysis
description: Analyze authorized, relevant financial records for affordability and repayment indicators without unsupported inference or automated adverse decisions.
---

# Financial Behavior Analysis

## Preconditions
- Confirm the institution's lawful basis, applicant notice/consent where required, purpose, jurisdiction, and data permissions.
- Use only records authorized for this application and product.
- Confirm data completeness, date range, currency, ownership, and whether values are verified or self-reported.
- In beta development, use synthetic data only.

## Analysis
- Reconcile income, recurring obligations, cash flows, and declared liabilities only where records support them.
- Normalize currencies and periods transparently; preserve original amounts.
- Distinguish gross/net income, recurring/one-off inflows, and observed/declared values.
- Identify missing periods, outliers, reversals, duplicated transactions, and uncertainty.
- Show formulas, assumptions, date windows, and sensitivity to incomplete data.
- Do not infer income or creditworthiness from social media, lifestyle, family, religion, ethnicity, or other unrelated personal attributes.

## Reporting
Present factual observations and limitations, not a definitive character judgment. Avoid unsupported affordability conclusions when source coverage is insufficient. Explain how a qualified reviewer can correct inputs.

## Decision boundary
The agent may summarize evidence and calculate policy-approved indicators, but must not autonomously approve, reject, price, or restrict financing.