# Skill sources and review notes

Review date: 2026-12-26.

The VELTOR-specific skill files are original project-tailored instructions, not direct copies of third-party skill bundles. The additional 46 skills were authored for the VELTOR use case with explicit boundaries around lawful data use, privacy, evidence provenance, uncertainty, tenant isolation and human oversight.

## Public upstream projects used as quality references

- [obra/superpowers](https://github.com/obra/superpowers): development workflow, TDD, systematic debugging, planning and agent collaboration.
- [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills): React/Next.js performance, composition patterns and interface quality.
- [anthropics/skills](https://github.com/anthropics/skills): official Agent Skills examples and testing patterns.

Repository popularity is an adoption signal, not proof of correctness, security or suitability. Before copying executable code or dependencies from upstream projects, review the exact license, source, dependencies, permissions and maintenance status.

## VELTOR-specific review principles

- Use synthetic/demo data by default; no production integration without explicit product, legal, privacy and security approval.
- AI is decision support for trained staff, not an autonomous financing approver/rejecter or fraud adjudicator.
- Separate verified facts, applicant claims, hypotheses and unknowns. Preserve source, timestamp, method, uncertainty and limitations.
- Never use religion, ethnicity, health, political beliefs, sexual orientation or other protected/sensitive traits, or proxies, to assess applicants.
- Do not bypass authentication, authorization, paywalls, CAPTCHAs, rate limits, robots rules or provider terms.
- No scraping of private accounts, leaked datasets or restricted records.
- Screening matches and anomaly signals require conservative disambiguation and human review.
- Islamic-finance interpretation depends on product, contract, institution, jurisdiction and Shariah supervisory board. Skills do not issue fatwas or certify compliance.
- Skills are instruction documents only. They do not create working runtime agents, data integrations, OCR infrastructure, models or legal permissions.

## Deliberate exclusions

- No stealth-browser or anti-bot-evasion instructions.
- No access-control circumvention or unauthorized data acquisition.
- No automatic financing approval/rejection or automatic fraud accusations.
- No use of protected traits or sensitive proxies as risk features.
- No inclusion of a third-party skill solely because it is popular.

## Review limitations

These files are engineering guidance, not a security audit, legal opinion, model validation report or regulatory certification. Production use requires jurisdiction-specific legal/privacy review, threat modelling, independent testing, model governance and operational approval.
