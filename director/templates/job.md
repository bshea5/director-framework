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

Linked decisions/spillover: none / D-YYYY-MM-DD-slug, S-YYYY-MM-DD-slug. Search linked ID in this job's ledger and its HISTORY.md, do not read whole history. Cross-ledger reference: <home-ledger>:S-YYYY-MM-DD-slug or <home-ledger>:D-YYYY-MM-DD-slug, search home ledger and its HISTORY.md for local ID after colon.
Interfaces touched: [contract name](../LEDGER.md#interfaces)
If the spillover boundary in director/PLAYBOOK.md is crossed, don't act on it. Finish unaffected work and report it under a Spillover heading in your final message.

## Scene
One sentence. What are we building?

## Why
Business or platform reason.

## Non-goals
- Do not build:
- Do not change:

## Invariants
Copy in every ledger World rule that applies, including security, privacy, cost and freshness, plus relevant taste rules: naming, logging, error handling.
- Must hold:
- Must never happen:

## Outputs
Files, tables, endpoints or contracts this job may create or change. Anything else is spillover.
- 

## Pipeline

### Inputs
- Source:
- Grain:
- Keys:
- Known quirks:

### Output data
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
- Ledger updates reported to Assistant Director
- Director approved final cut
