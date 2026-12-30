---
tags:
  - design
  - ai
  - claude-code
aliases:
  - Director playbook repo layout
---
# Director Playbook Repo Skeleton

Vendor-neutral structure for using the Data Platform Director Playbook at work with Claude now, another platform or model later.

Core idea: keep craft in Markdown you own. Platform instructions are thin adapters. Models are casting, not identity.

First confirm surface at work: Claude Code in a repo, Enterprise chat, or API. This skeleton assumes repo/CLI. If surface differs, adapters and skills change.

Merge into existing work standards, data policy, PR template, and CODEOWNERS. Do not fork them.

To start a new project or resume as Assistant Director, see [GETTING-STARTED.md](GETTING-STARTED.md).

## Layers

Rule of thumb:

- Always true? Playbook
- True for this project? Ledger
- Repeatable procedure? Skill
- Who does it? Agent role
- Platform quirk? Instructions adapter

### 1. Playbook = constitution

Plain Markdown, vendor neutral. Taste, invariants, upstream gate, final cut. Always applies. Not a skill, because skills get invoked and a constitution should not be optional.

Single source rule: templates live only in director/templates/, skills only in skills/, upstream gate, spillover, context, and ticket policy only in director/PLAYBOOK.md. Other files link, do not restate. Duplication drifts.

### 2. Ledger = project script

One ledger per outcome, not per repo. Start one ledger at LEDGER.md, most projects stay there. Split only when all apply: separate upstream-gate decision, can close independently, and different owner, audience, sign-off, or timeline. Ledger name is lowercase outcome slug, not team/person. Same outcome sequential work is phases: job-group headings inside one ledger, no phase file. Assistant Director proposes split, Director approves, never silent.
Second outcome: AD proposes, Director approves one migration job. Move root LEDGER.md and jobs/ to ledgers/<first>/, create ledgers/<second>/LEDGER.md and jobs/, move evidence with its ledger, update AGENTS index, ticket links, job relative links. HISTORY.md moves if exists, otherwise archive trigger only.
AGENTS.md indexes path, one-line outcome, depends-on only. No status/counts in index; ledger status frontmatter: active, blocked, closed. AD updates status/updated after each job/status change. Closed ledgers stay indexed, frontmatter shows closed. Depends-on means cannot close until named ledger closes; work may start unless job says otherwise. Index outcome is pointer label, ledger Intent wins, no sensitive detail in index. Shared rule repeated across ledgers promotes to playbook.
Built from director/templates/ledger.md. Source of truth. Assistant Director reads one ledger core at a time; crew reads job call sheet.

Ledger location matters: project ledgers may hold sensitive business detail. Keep ledger in project repo with right visibility and retention, playbook/skills in platform repo, link both ways.

### 3. Skills = repeatable crew procedures

Skill = how to do a job well. Not the whole philosophy.

V1 active, after confirming surface:

- write-ledger
- scout-evidence-packet
- review-against-ledger

Stubs below are manual procedures, not working auto skills, until they have triggers, frontmatter, and failure modes. Canonical skills live in skills/. To auto-discover, link or copy into platform folder when adopting, e.g. Claude Code .claude/skills/\<name\>/SKILL.md with name/description frontmatter. Repo-root skills/ alone is not auto-discovered.

### 4. Agents = casting

Ledgers and jobs name roles, never models. The Director is whoever is directing the work.

| Role | Does | Model strength | Tools |
|---|---|---|---|
| assistant-director | Orchestrates jobs, plans, cross-examines, logs, reviews | Strongest reasoning, human picks at session start | All (main session, no role file) |
| crew | Bounded implementation | Capable, mid-cost | All |
| fast-crew | Small, well-specified jobs | Fast, cheap | All |
| scout | Reads broadly, returns evidence | Long context or local | Read and search only |

When adopting on a platform, the agent creates that platform's role files from this table, setting a model that matches each role's strength, by family name rather than a dated version, and the Director approves them. When the platform's models change, regenerate the role files the same way. Role files hold settings and a pointer to the playbook, no rules. If the platform can't enforce a tool limit, say so.

Agent permissions: define what crew may run unattended: shell, prod query.

### 5. Instructions = thin adapters

Tiny platform files that import canonical docs. Never put real rules only in Claude instructions. That locks you in. Verify loaded context in each tool before trusting adapter. Import expands inline, it does not save context.

Precedence: safety/data rules > playbook invariants > approved ledger > job > skill > chat. Ledger vs ledger: neither wins by position, stop affected work, Director decides, update both. If the Director's instruction conflicts with a rule or the ledger, show the conflict and wait. Once confirmed, update what was written, then act. Final cut, safety and data rules can't be changed this way.

## Repo shape

The framework repo:

```text
data-platform/
  GETTING-STARTED.md
  AGENTS.md
  CLAUDE.md
  director/
    PLAYBOOK.md
    templates/
```

## Project layout

```text
project/
  AGENTS.md           entry point; says where the ledger starts
  CLAUDE.md           adapter; imports AGENTS.md and director/PLAYBOOK.md
  LEDGER.md           core: intent, rules, interfaces, open questions/jobs, open spillover
  HISTORY.md          archived closed history, created on size trigger, load on demand
  jobs/               one file per job
  .claude/agents/     generated role files crew/fast-crew/scout (Claude Code)
  .claude/commands/   generated /assistant-director and /ad alias, point to canonical prompt
  director/           copied from the framework; don't edit here
    PLAYBOOK.md
    templates/
# multi-ledger variant, second outcome only:
  ledgers/<name>/LEDGER.md  core, jobs/ beside it, HISTORY.md on archive trigger
  AGENTS.md index: path, outcome, depends-on. No status in index.
```

## AGENTS.md

Canonical agent entry point. Vendor neutral. Keep short, under about 100 lines.

```md
# Agents

Framework source: <framework repo> commit <sha>
Ledger starts at LEDGER.md, or AGENTS.md indexes ledgers/<name>/LEDGER.md. Main session is Assistant Director unless told otherwise; queue/report only on /assistant-director or /ad, quick questions need no crew or ledger update. Load by role:
- Assistant Director: director/PLAYBOOK.md + one ledger core, history on demand. Multiple ledgers, no argument: index report by searching frontmatter/headings, recommend, Director picks. Named ledger: that core, other ledgers linked rows by search only. Check job matches ledger before spawning crew; give crew job path + linked IDs, do not paste ledger/history.
- Crew/fast-crew: director/PLAYBOOK.md + job file, linked rows by search only.
- Scout: question + evidence template + data gate + glossary if domain terms matter.
Precedence: safety/data rules > playbook invariants > approved ledger > job > skill > chat. Ledger vs ledger: neither wins by position, stop affected work, Director decides, update both. If the Director's instruction conflicts with a rule or the ledger, show the conflict and wait. Once confirmed, update what was written, then act. Final cut, safety and data rules can't be changed this way.
Data gate (link company policy, do not restate it):

- Approved tools only.
- No secrets in repo, chat, ledger, or evidence packet.
- No prod rows, PHI, or PII unless in approved system.
- Evidence snippets redacted. Sample records only if approved and redacted.
- Approvals: see Final cut in director/PLAYBOOK.md.
```

Add separate DATA-RULES.md only if team adopts and company policy needs a local index.

Adapter per platform. Verify import expands; do not assume @import elsewhere.

## CLAUDE.md adapter

```md
@AGENTS.md
@director/PLAYBOOK.md

Do not store rules here that are not in director/PLAYBOOK.md or AGENTS.md.
```

## Templates and tickets

director/templates/ledger.md, director/templates/job.md, director/templates/evidence-packet.md are single source. director/PLAYBOOK.md links to them, does not embed copies.

Ticket policy: director/PLAYBOOK.md, [Tickets: visibility, not execution](director/PLAYBOOK.md#tickets-visibility-not-execution).

## Skill stubs

Write-ledger: input intent, audience, decision supported. Output one ledger per outcome from template, index entry if multiple. Must pass upstream gate. Stop for taste, risk, final-cut decisions.

Scout-evidence-packet: read broadly, return evidence packet, citations for load-bearing claims, unknowns and coverage gaps, redacted snippets. Do not decide.

Review-against-ledger: check diff against intent, upstream gate, invariants, interfaces, tests, unlogged spillover, cross-ledger linked IDs resolve. Flag silent grain/key/metric changes. Director approves final cut.
