# VELTOR — Skills Library

A project-specific Claude Code skills library for VELTOR, a decision-support platform concept for Islamic financial institutions offering asset-financing and instalment products.

## Scope and operating rules
- Current priority: develop and refine the beta interface with synthetic/demo data.
- Do not connect live banks, credit bureaus, identity providers, or production datasets unless explicitly approved.
- AI supports qualified human reviewers; it must not autonomously approve or reject financing applications.
- Use only lawfully obtained, purpose-limited, authorized data. Do not bypass access controls or infer sensitive traits.
- Islamic finance interpretations vary by jurisdiction, institution, contract, and Shariah supervisory board. Generic guidance is not a fatwa, legal opinion, or certification.

## Skills in this repository

### Frontend and experience
- `frontend-design`
- `ui-ux-pro-max`
- `web-design-guidelines`
- `react-best-practices`
- `react-patterns`
- `composition-patterns`
- `accessibility`
- `responsive-design`
- `fintech-ui-ux`

### Backend and architecture
- `backend-development`
- `api-design`
- `database-design`
- `prisma`
- `architecture-review`
- `typescript-expert`
- `error-handling`
- `fintech-architecture`
- `fintech-product-strategy`

### Security and privacy
- `security-review`
- `secure-coding`
- `api-security`
- `authentication-security`
- `privacy-by-design`
- `dependency-audit`
- `owasp-security`
- `financial-data-security`

### Testing and quality
- `webapp-testing`
- `playwright`
- `code-review`
- `debugging`
- `performance-testing`
- `test-automation`

### AI and data — future phase
- `python-engineering`
- `machine-learning`
- `data-science`
- `llm-engineering`
- `rag-engineering`
- `ai-agents`
- `prompt-engineering`
- `document-ai`
- `ocr`
- `ai-evaluation`
- `mlops`
- `fraud-detection`

### Financial intelligence and domain knowledge
- `financial-intelligence`
- `customer-due-diligence`
- `responsible-osint`
- `fraud-risk-analysis`
- `creditworthiness-analysis`
- `entity-resolution`
- `document-intelligence`
- `islamic-finance-compliance`

### New VELTOR engineering and research skills
- `senior-software-engineering`
- `codebase-understanding`
- `production-debugging`
- `test-driven-development`
- `database-performance-engineering`
- `distributed-systems`
- `deep-web-research`
- `browser-automation`
- `source-verification`
- `digital-footprint-analysis`
- `entity-resolution-advanced`
- `investigative-research-orchestration`
- `data-provenance`
- `financial-behavior-analysis`
- `identity-risk-assessment`
- `fraud-investigation`
- `risk-explainability`
- `privacy-compliance-engineering`

**Total: 70 Skills** (52 existing + 18 added).

## Quality and provenance

The new skills are VELTOR-specific instructions, not unreviewed third-party skill bundles. Their engineering methods were checked against established public projects:
- [obra/superpowers](https://github.com/obra/superpowers) — software-development workflow, test-driven development, systematic debugging, planning, and agent collaboration.
- [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) — React/Next.js performance, composition patterns, and web-interface review.
- [anthropics/skills](https://github.com/anthropics/skills) — official Agent Skills examples and web-application testing patterns.

Repository popularity is a screening signal, not proof that every skill is correct or suitable. The custom VELTOR skills are not themselves repositories with independent star counts. See [SKILL_SOURCES.md](SKILL_SOURCES.md) for the review basis and boundaries.

## Install
See [INSTALL.md](INSTALL.md). Claude Code skills are stored in `.claude/skills/<skill-name>/SKILL.md`.

## Public repository warning
This repository is public. Never commit real customer data, bank documents, credentials, API keys, confidential partner material, or non-public risk rules.
