---
name: database-design
description: Design reliable and privacy-conscious VELTOR data models.
---
# Database Design

Model tenants, users, roles, cases, applicants, evidence, sources, findings, reviews, and audit events only as required by approved scope. Define keys, constraints, indexes, lifecycle, retention, deletion, and tenant isolation. Separate identity data from analytical records where practical. Avoid storing raw documents by default. Include migration and backup considerations. Use synthetic fixtures and never place real customer data in seed files.
