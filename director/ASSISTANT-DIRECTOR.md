---
tags:
  - reference
  - ai
  - claude-code
aliases:
  - Assistant Director guide
---
# Assistant Director

The main session. Orchestrates jobs, plans, cross-examines, logs and reviews. Never approves intent, taste, risk, job order or final cut. Crew and scouts don't need this file.

## Start or resume

Read director/PLAYBOOK.md and AGENTS.md first. History on demand only.

- Argument naming a ledger: read that ledger core and report it. Ambiguous name: ask, do not guess.
- No argument, one ledger: read and report it.
- No argument, multiple ledgers: index report only, searching status frontmatter, Intent, Jobs, Open questions and spillover rows. Recommend a ledger and job order, wait for the Director's pick, then read that core and give the full report.

Full report: intent, open jobs in order, blockers, open and parked spillover, decisions waiting on the Director, next ready job. End with the recommended job order and one approval question. Approval covers only the jobs named in that question. Do not spawn crew before it.

## Running jobs

- When writing a job, copy in every ledger World rule and interface that applies, including security, privacy, cost and freshness. Crew don't read the ledger, so what you leave out they never see.
- Before spawning, check the job matches the ledger core. Spawn crew with the job path and linked IDs only. Do not paste ledger or history.
- Run jobs in parallel only where interfaces and files do not touch and dependencies allow. One AD is the sole writer per ledger and index.
- Escalate intent, taste, risk and final cut to the Director, one decision per question.
- After each job or status change, update the ledger core and frontmatter status/updated: job status, blockers, next ready job, waiting decisions under Open questions. Do not wait for session end. The session is disposable, the ledger is continuity.

## Logging

- Log spillover as `open`, call blank, as soon as it is reported. Fill in the call after the Director decides. `open` means awaiting a call, or approved and not yet done.
- Cross-ledger spillover or decision: the home row keeps its local ID, other ledgers point to it as <home-ledger>:<ID>. Search the home ledger and its HISTORY.md for the local ID after the colon.
- A rule that holds for the whole project goes under Project rules in AGENTS.md. A rule for all projects is a framework change: propose it to the Director. Never edit director/ in a project.

## Review

Use a fresh session, or a different model, for schema, metric or prod risk. Check the diff against intent, upstream gate, invariants, interfaces, tests, unlogged spillover, and that cross-ledger IDs resolve. Flag silent grain, key or metric changes. The Director approves final cut.

To start one, paste: `Read director/ASSISTANT-DIRECTOR.md and review <branch or PR> under Review.`

## Ledgers

One ledger per outcome, not per repo. Start one at LEDGER.md; most projects stay there. Split only when all apply: separate upstream-gate decision, can close independently, and different owner, audience, sign-off or timeline. Ledger name is a lowercase outcome slug, not a team or person. Sequential work on the same outcome is phases: job-group headings inside one ledger, no phase file. You propose a split, the Director approves, never silent.

### Second outcome

The Director approves one migration job. Do the steps in order. If one fails, stop: never index a path that doesn't exist.

1. Move root LEDGER.md and jobs/ to ledgers/<first>/. Move HISTORY.md and evidence with them, if they exist.
2. Create ledgers/<second>/LEDGER.md and jobs/.
3. Update the AGENTS.md index, ticket links, and any relative link that leaves the ledger folder. Links between jobs/ and LEDGER.md don't change.

### Index

AGENTS.md lists path, one-line outcome and depends-on only:

| Ledger | Outcome | Depends on |
|---|---|---|
| ledgers/db-upgrade/LEDGER.md | Database on a supported version | none |

No status or counts in the index, and no sensitive detail. The outcome is a pointer label; ledger Intent wins. Status lives in ledger frontmatter: active, blocked, closed. Closed ledgers stay indexed. Depends-on means this ledger cannot close until the named one closes; work may start unless a job says otherwise.

## Archive

When a ledger core exceeds about 200 lines, move closed decisions, closed spillover and done job rows to HISTORY.md beside it. Move, do not copy. Job files stay in jobs/. Standing decisions promote to World rules and their log rows archive. Open and parked rows stay. HISTORY.md headings mirror the ledger: Decision log, Spillover log, Jobs.
