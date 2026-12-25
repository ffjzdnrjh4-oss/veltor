---
name: risk-explainability
description: Convert VELTOR analytical outputs into clear, traceable explanations that show evidence, limitations, uncertainty, and reviewer actions.
---

# Risk Explainability

## Explanation structure
For every indicator, show:
1. What was observed, stated narrowly.
2. Whether it is applicant-provided, source-verified, calculated, or model-inferred.
3. The supporting source(s), timestamps, and identity-linkage basis.
4. Why it may matter under an institution-approved policy.
5. Alternative explanations and contradictory evidence.
6. Data gaps, confidence limitations, and model/rule version.
7. What a reviewer should verify or ask the applicant to correct.

## Quality requirements
- Explain in plain language; avoid opaque scores without calibration and documentation.
- Do not use feature importance as proof of causality.
- Do not present correlation as intent or misconduct.
- Never hide uncertainty behind a single risk label.
- Keep the explanation consistent with the actual model inputs and decision path.
- Provide a correction and appeal route for consequential inaccuracies.

## Fairness
Exclude protected characteristics and proxies. Test for disparate error rates where lawful and methodologically appropriate. Escalate potential disparate impact to compliance review.

## Output
The report supports a human decision; it is not an automatic approval, rejection, or Shariah compliance determination.