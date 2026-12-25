---
name: authentication-security
description: Review and implement secure identity and session flows.
---
# Authentication Security

Use established authentication libraries and current framework guidance. Protect sessions with secure cookie settings, rotation, expiry, CSRF controls where relevant, and safe logout. Enforce MFA or step-up authentication for sensitive operations where product requirements call for it. Separate authentication from authorization and apply least privilege. Do not build custom cryptography or store plaintext passwords. Never expose tokens in logs or client storage unnecessarily.
