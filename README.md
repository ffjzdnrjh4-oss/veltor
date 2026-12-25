# VELTOR — Intelligence Skills

Project-specific Claude Code skills for VELTOR, a decision-support platform concept for Islamic financial institutions offering asset financing and instalment products.

## Current stage
- Improve the beta interface using synthetic/demo data.
- No live bank, bureau, identity-provider, or production-data integrations unless explicitly approved.
- AI supports qualified human reviewers; it does not autonomously approve or reject applications.
- Use only lawfully obtained, purpose-limited data. Never bypass access controls or infer sensitive traits.
- Shariah interpretations vary. Generic guidance is not a binding religious or legal ruling.

## Included skills
1. `fintech-product-strategy` — requirements, workflows, scope control.
2. `fintech-architecture` — maintainable, secure application architecture.
3. `financial-intelligence` — evidence-led research summaries.
4. `customer-due-diligence` — proportionate, lawful due diligence.
5. `responsible-osint` — ethical public-source research.
6. `fraud-risk-analysis` — explainable indicators and human review.
7. `creditworthiness-analysis` — transparent affordability analysis.
8. `entity-resolution` — cautious identity and record matching.
9. `document-intelligence` — safe document/OCR workflow design.
10. `financial-data-security` — privacy, access control, threat modelling.
11. `islamic-finance-compliance` — Shariah-aware issue spotting.
12. `fintech-ui-ux` — high-trust enterprise interface design.

## Installation
See [INSTALL.md](INSTALL.md). Skills live in `.claude/skills/<skill-name>/SKILL.md`.

## Public repository warning
Do not commit customer information, bank documents, credentials, API keys, internal risk rules, or confidential partner material.
