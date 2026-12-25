# Install VELTOR skills in Claude Code

## Clone
```bash
git clone https://github.com/ffjzdnrjh4-oss/veltor.git
cd veltor
```

## Add to the VELTOR application repository
Copy the skills folder and agent instructions into the root of the application repository:

```bash
cp -R .claude /path/to/your/veltor-app/
cp AGENTS.md /path/to/your/veltor-app/AGENTS.md
```

If the application already has `.claude/skills` or `AGENTS.md`, merge carefully; do not overwrite project-specific instructions or existing skills.

## Expected structure
```text
AGENTS.md
.claude/skills/
  fintech-product-strategy/SKILL.md
  fintech-architecture/SKILL.md
  financial-intelligence/SKILL.md
  customer-due-diligence/SKILL.md
  responsible-osint/SKILL.md
  fraud-risk-analysis/SKILL.md
  creditworthiness-analysis/SKILL.md
  entity-resolution/SKILL.md
  document-intelligence/SKILL.md
  financial-data-security/SKILL.md
  islamic-finance-compliance/SKILL.md
  fintech-ui-ux/SKILL.md
```

Skills are instruction files, not software packages. They do not create APIs, integrations, databases, models, or production capabilities by themselves.

## Security
This repository is currently public. Never commit real customer data, bank documents, credentials, API keys, internal risk rules, or confidential partner information.
