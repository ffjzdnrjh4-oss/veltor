# Install VELTOR skills in Claude Code

## 1. Clone the skills repository
```bash
git clone https://github.com/ffjzdnrjh4-oss/veltor.git
cd veltor
```

## 2. Copy skills into the VELTOR application repository
Run from this repository, replacing the destination with the local path to your actual VELTOR application:

```bash
cp -R .claude /path/to/your/veltor-app/
cp AGENTS.md /path/to/your/veltor-app/AGENTS.md
```

If the application already contains `.claude/skills`, merge the directories; do not overwrite existing project-specific skills. If it already has `AGENTS.md`, merge the VELTOR safety and scope rules into it instead of replacing it.

## 3. Verify the structure
The application should contain `.claude/skills/<skill-name>/SKILL.md` for each skill. Open the project in Claude Code and ask it to list the available project skills and summarize the VELTOR agent rules.

## Important
- Skills are instruction files, not installed software packages. They do not independently add APIs, integrations, databases, OCR engines, ML models, or production capabilities.
- Frontend/backend/security/testing skills can guide current implementation. AI/ML skills are preparatory guidance for a later phase.
- The current VELTOR beta should continue using synthetic demo data unless a production integration is explicitly approved.
- This repository is public. Never commit customer information, bank documents, credentials, API keys, confidential partner material, or internal risk rules.
