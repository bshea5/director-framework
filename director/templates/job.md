---
tags:
  - reference
  - ai
  - claude-code
aliases:
  - Director job template
---
# Job: <short name>

Keep the Pipeline or Service block, whichever fits, and delete the other.

## Role
crew / fast-crew

## Scene
One sentence. What are we building?

## Why
Business or platform reason.

## Non-goals
- Do not build:
- Do not change:

## Invariants
- Must hold:
- Must never happen:

## Pipeline

### Inputs
- Source:
- Grain:
- Keys:
- Known quirks:

### Outputs
- Table, file, report, or tool:
- Grain:
- Keys:
- Freshness:

### Acceptance tests
- Row count or reconciliation:
- Uniqueness:
- Null checks:
- Freshness:
- Sample records checked:
- Rerun and backfill test:

### Failure modes
- If input is late:
- If schema changes:
- If duplicates appear:
- Alerting:

## Service
- Callers affected, and whether it breaks them:
- Can a message be lost or sent twice:
- If a dependency is down or slow:
- Secrets, access or data touched:
- Acceptance tests:
- How we'll know it's failing:

## Decisions allowed
Agent may decide:
- 

Agent must ask the Director:
- 

## Done means
- Code complete
- Tests pass
- Docs updated
- Ledger updated
- Director approved final cut
