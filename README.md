# VELTOR — Skills Library

A project-specific Claude Code skills library for VELTOR, a decision-support platform concept for Islamic financial institutions offering asset-financing and instalment products.

## Scope and operating rules
- Develop and refine the beta with synthetic/demo data by default.
- Do not connect live banks, credit bureaus, identity providers or production datasets without explicit approval.
- AI supports qualified human reviewers; it must not autonomously approve or reject financing.
- Use only lawfully obtained, purpose-limited, authorized data. Never bypass access controls or infer sensitive traits.
- Islamic-finance interpretation is product-, contract-, institution- and jurisdiction-specific. Generic guidance is not a fatwa, legal opinion or certification.

## Skills
- **70 foundation Skills** covering frontend, backend, security, privacy, testing, AI/ML, financial intelligence, responsible research and Islamic finance.
- **46 expanded VELTOR Skills** covering orchestration, document and identity analysis, financial assessment, research, screening, model governance, audit and reviewer workflows.
- **1 PDF-processing Skill**: `pdf-inspector`, for safe page-aware PDF classification and extraction using the official Firecrawl PDF Inspector engine.
- **1 developer voice-workflow Skill**: `voice-agent-interface`, for optional local-first voice dictation into developer-facing AI agents. It explicitly excludes applicant voice capture or profiling.

**Total: 118 Skills.**

## Safety and implementation boundary
Skills are instruction documents for Claude Code. They do not themselves create runtime agents, connect APIs, grant legal access to registries, install OCR/models or validate regulatory compliance. Each capability must be implemented and tested in the application. Keep external integrations mocked/disabled until separately approved. Use synthetic fixtures, provenance, uncertainty handling, tenant isolation and human review for consequential findings.

The PDF Inspector and voice-workflow Skills describe optional integrations in the appropriate application or developer workstation. This Skills-only repository does not receive runtime dependencies and does not install desktop applications.

## Quality and provenance
The VELTOR-specific skills are original project-tailored instructions. Engineering methods are informed by [obra/superpowers](https://github.com/obra/superpowers), [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills), [anthropics/skills](https://github.com/anthropics/skills), [Firecrawl PDF Inspector](https://github.com/firecrawl/pdf-inspector), and [Voicetypr](https://github.com/ideaplexa/voicetypr) as a reference for optional local-first dictation.

See [SKILL_SOURCES.md](SKILL_SOURCES.md) for review boundaries. Popularity is not proof of quality or safety.

## Install
See [INSTALL.md](INSTALL.md). Skills are stored in `.claude/skills/<skill-name>/SKILL.md`.

## Public repository warning
Never commit real customer data, bank documents, credentials, API keys, confidential partner material or non-public risk rules.
