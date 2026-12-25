---
name: investigative-research-orchestration
description: Coordinate bounded, parallel research subtasks for VELTOR and consolidate results into an auditable evidence-led investigation.
---

# Investigative Research Orchestration

## Plan
- Translate the approved purpose into a finite set of research questions.
- Split questions into independent, non-overlapping subtasks with explicit source and data boundaries.
- Assign each task a budget: domains, requests, time, output size, and retention.
- Use specialist workers only where they add distinct value; avoid duplicate searches.
- Pass only the minimum identifiers and context needed by each worker.

## Execution
- Run independent tasks concurrently when safe; serialize dependent tasks.
- Persist task status, timestamps, query history, source IDs, errors, and checkpoints.
- Treat every worker output as untrusted until source verification.
- Detect duplicate claims and shared-source dependencies.
- Retry transient failures with bounded backoff; do not retry authorization failures as a workaround.
- Stop or pause when identity ambiguity, legal basis, or source authorization is unresolved.

## Synthesis
- Deduplicate findings without losing source lineage.
- Separate facts, applicant claims, allegations, hypotheses, and unknowns.
- Preserve contradictions and negative search results with their limited scope.
- Do not let one worker's conclusion silently become another worker's ground truth.

## Completion
Report tasks completed, skipped, blocked, failed, budget consumed, coverage gaps, and reviewer actions required. A partially completed investigation must be labelled partial.