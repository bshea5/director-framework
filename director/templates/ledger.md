---
tags:
  - reference
  - ai
  - claude-code
aliases:
  - Director project ledger template
owner:
status:
updated:
data_classification:
stakeholders:
metric_owner_signoff:
report_sunset_or_review_date:
---

# Project: <name>

## Intent
- Outcome:
- Audience:
- Decision supported:
- Success looks like:

## Upstream gate
Answer the upstream gate in director/PLAYBOOK.md before writing jobs.
- Decision (fix upstream / report for now / both):
- Upstream-fix owner and date, or "no owner, report is permanent by choice":
- Report sunset date, if temporary:

## Non-goals
- Not building:
- Out of scope:

## World rules
- Invariants:
- Naming standards:
- Grain and keys:
- Freshness and SLA:
- Cost limits:
- Security and privacy rules:

## Interfaces
- Inputs:
- Outputs:
- Contracts:
- Owners:

## Risks and failure modes
- What can break:
- How we detect it:
- How we recover:
- Rollback plan:

## Decision log
| ID | Decision | Alternatives rejected | Why | Decided by |
|---|---|---|---|---|

ID is date-slug, e.g. D-2026-12-30-utc-dates-ingest. Slug includes job or area.

## Spillover log (open/parked)
| ID | Spillover | Status | Call + approver name | Why / impact | Owner + review date, or PR |
|---|---|---|---|---|---|

Status: open, parked, done, rejected, promoted. ID is date-slug, e.g. S-2026-12-30-utc-dates-ingest.

LEDGER.md is core: intent, world rules, interfaces, open questions, open jobs, open/parked spillover, standing decisions. When it exceeds about 200 lines, Assistant Director archives closed decisions, closed spillover, and completed jobs to HISTORY.md beside it. Move, do not copy. Standing decisions promote to World rules, log row archives. Open/parked stay. HISTORY headings mirror ledger: Decision log, Spillover log, Jobs. Job links search this ledger and its HISTORY.md; cross-ledger links search named ledger.

## Open questions
Waiting Director decisions go here, marked Director decision.
- 

## Jobs
- [ ] Job 1: (Role: )
- [ ] Job 2: (Role: )
- [ ] Job 3: (Role: )

## Review gates
- Upstream gate passed:
- Plan approved by the Director:
- Code reviewed:
- Data validated:
- Deploy approved:
- Backfill approved:
- Parked spillover transferred or rejected:
