---
name: codebase-understanding
description: Map an unfamiliar VELTOR codebase safely before implementing changes; use when onboarding, debugging cross-module behavior, or planning refactors.
---

# Codebase Understanding

## Reconnaissance
- Read root instructions, package manifests, lockfiles, README, environment examples, and CI workflows.
- Map application entry points, routing, UI composition, API handlers, services, persistence, background jobs, and integrations.
- Identify domain models, validation schemas, authorization checks, audit events, and error-handling conventions.
- Trace one representative user flow end-to-end, including data ownership and trust boundaries.
- Locate tests and determine how to run them before changing code.
- Inspect git status and recent history; do not overwrite unrelated work.

## Produce a concise map
Document:
- runtime and framework versions;
- major modules and their responsibilities;
- data flow and persistence boundaries;
- authentication, authorization, and tenant isolation;
- external dependencies and feature flags;
- test, lint, typecheck, and build commands;
- known gaps and assumptions.

## Change safety
- Do not infer architecture from filenames alone; verify imports and call sites.
- Search for all consumers before changing a public type, API, schema, or shared component.
- Preserve existing behavior unless the request explicitly changes it.
- Avoid broad file dumps; inspect targeted files and follow the call graph.
- If the repository is incomplete or commands cannot run, state that limitation.

## VELTOR
Treat all applicant data as sensitive. In the current beta, use only synthetic/demo records. Do not enable live data connectors or change risk policy without explicit approval.