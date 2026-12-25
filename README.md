# VELTOR — Skills Library

A project-specific Claude Code skills library for VELTOR, a decision-support platform concept for Islamic financial institutions offering asset-financing and instalment products.

## Scope and operating rules
- Current priority: develop and refine the beta interface with synthetic/demo data.
- Do not connect live banks, credit bureaus, identity providers, or production datasets unless explicitly approved.
- AI supports qualified human reviewers; it must not autonomously approve or reject financing applications.
- Use only lawfully obtained, purpose-limited, authorized data. Do not bypass access controls or infer sensitive traits.
- Islamic finance interpretations vary by jurisdiction, institution, contract, and Shariah supervisory board. Generic guidance is not a fatwa, legal opinion, or certification.

## Skills in this repository

### Existing foundation — 70 Skills
The repository retains the original 70 skills covering frontend, backend, security, privacy, testing, AI/ML, financial intelligence, responsible research, Islamic finance, and VELTOR-specific engineering. See the existing skill folders under `.claude/skills/`.

### Expanded VELTOR agent capabilities — 46 additional Skills
**Orchestration and workflow**
- `agent-orchestration-engineering`
- `agent-state-machines`
- `tool-integration-engineering`
- `human-review-workflows`
- `workflow-orchestration`
- `event-driven-architecture`

**Documents, identity and financial analysis**
- `bank-statement-intelligence`
- `document-forensics`
- `income-verification-engineering`
- `financial-data-reconciliation`
- `financial-anomaly-detection`
- `identity-verification-engineering`
- `identity-data-reconciliation`
- `entity-matching-evaluation`
- `affordability-analysis`
- `business-verification-engineering`
- `corporate-registry-research`
- `business-income-analysis`
- `duplicate-application-detection`

**Research, screening and source governance**
- `official-registry-research`
- `authorized-source-integration`
- `source-reliability-scoring`
- `source-freshness-monitoring`
- `sanctions-pep-screening`
- `adverse-media-screening`
- `watchlist-screening`
- `screening-match-resolution`

**Risk, model governance and explainability**
- `financial-risk-policy-engine`
- `model-calibration-validation`
- `fraud-pattern-analysis`
- `financial-risk-scoring`
- `decision-explainability`
- `evidence-based-reporting`
- `agent-evaluation-benchmarking`
- `ai-fairness-auditing`

**Islamic finance and jurisdictional review**
- `shariah-product-structure-analysis`
- `islamic-finance-contract-review`
- `jurisdictional-compliance-mapping`

**Security, audit and production engineering**
- `financial-audit-trail-engineering`
- `multi-tenant-security`
- `production-observability`
- `resilient-api-integration`
- `production-readiness-review`

**Reviewer interface and evidence visualization**
- `financial-investigation-dashboard`
- `evidence-visualization`
- `risk-workflow-ux`

**Total: 116 Skills** (70 existing + 46 added).

## Safety and implementation boundary
Skills are instruction documents for Claude Code. They do not themselves create runtime agents, connect APIs, grant legal access to registries, install OCR/models, or validate regulatory compliance. Each capability must be implemented and tested in the application. Keep external integrations mocked/disabled until separately approved. All new skills require synthetic fixtures, provenance, uncertainty handling, tenant isolation where applicable, and human review for consequential findings.

## Quality and provenance
The new skills are original VELTOR-specific instructions, not unreviewed third-party bundles. Engineering methods are informed by established public projects:
- [obra/superpowers](https://github.com/obra/superpowers) — software-development workflow, TDD, systematic debugging and agent collaboration.
- [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) — React/Next.js performance, composition patterns and interface review.
- [anthropics/skills](https://github.com/anthropics/skills) — official Agent Skills examples and testing patterns.

Popularity is not proof of quality or safety. See [SKILL_SOURCES.md](SKILL_SOURCES.md) for review boundaries.

## Install
See [INSTALL.md](INSTALL.md). Claude Code skills are stored in `.claude/skills/<skill-name>/SKILL.md`.

## Public repository warning
This repository is public. Never commit real customer data, bank documents, credentials, API keys, confidential partner material, or non-public risk rules.
