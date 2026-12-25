# Skill sources and review notes

Review date: 2026-12-26.

This file records the upstream projects used as quality references when authoring the 18 VELTOR-specific skills. The new `.claude/skills/*/SKILL.md` files are original, project-tailored instructions; they are not presented as direct imports or as independently popular GitHub repositories.

## Public upstream projects reviewed

| Project | Observed GitHub popularity at review | Why it was considered |
|---|---:|---|
| [obra/superpowers](https://github.com/obra/superpowers) | approximately 343k stars | Established agentic software-development methodology; includes TDD, systematic debugging, planning, subagent workflows, and verification. MIT-licensed. |
| [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) | approximately 36k stars | Official Vercel agent-skill collection, including React/Next.js performance, composition patterns, and interface guidelines. MIT-licensed. |
| [anthropics/skills](https://github.com/anthropics/skills) | approximately 210k stars | Official Anthropic Agent Skills examples and reference implementations. The repository notes that many skills are Apache-2.0; check each subfolder's license before copying any upstream asset. |

Star counts are approximate snapshots from the review date and can change. Stars measure adoption/popularity, not correctness, security, or suitability. No claim is made that every individual skill in these repositories has a positive independent review record.

## How the upstream work informed VELTOR skills

- `test-driven-development` and `production-debugging`: methodology adapted from Superpowers' test-first and root-cause-first workflows.
- `senior-software-engineering`, `codebase-understanding`, `database-performance-engineering`, and `distributed-systems`: authored for VELTOR using conventional production engineering practices; not claimed to be upstream Superpowers skills.
- Research and financial-risk skills: original VELTOR-specific instructions. They emphasize source verification, provenance, conservative identity matching, privacy, and human review. They are not represented as third-party GitHub skills with star counts.

## Deliberate exclusions

- No stealth-browser or anti-bot-evasion instructions.
- No bypassing authentication, paywalls, CAPTCHAs, rate limits, or access controls.
- No scraping of private accounts, leaked datasets, or restricted records.
- No automatic financing approval/rejection.
- No use of religion, ethnicity, health, political beliefs, or other sensitive traits as risk features or proxies.
- No third-party skill was included solely because it had a high star count.

## Review limitations

A GitHub star count is not a security audit. Before adopting any upstream code, scripts, dependencies, or executable tooling, separately review its exact source, license, dependencies, permissions, and maintenance status. These VELTOR skill files are instruction documents; they do not install browser infrastructure, search APIs, databases, OCR engines, models, or external integrations.
