---
tags:
  - howto
  - ai
  - claude-code
aliases:
  - Bootstrap a project with the director framework
---
# Getting started

To start a new project, open an agent in its empty repo and paste:

```text
Bootstrap this project from the Director framework at <framework repo URL>.
Read director/PLAYBOOK.md, director-playbook-repo-skeleton.md and director/templates/ first.

1. Before creating anything, ask me for intent: outcome, audience, decision supported, success. Run the upstream gate with me. Don't invent answers.
2. Propose the files you'll create and wait for my approval.
3. Create the skeleton's project layout: copy director/ and note source commit in AGENTS.md only, format Framework source: <repo> commit <sha>; add AGENTS.md, the CLAUDE.md adapter, LEDGER.md from the template and this platform's role files for crew/fast-crew/scout, each with a model set, and platform Assistant Director command, e.g. Claude Code .claude/commands/assistant-director.md, short file pointing to Start Assistant Director prompt below, regenerate when director/ recopied. Assistant Director is main session, no role file; human picks strongest-reasoning model at session start. In AGENTS.md, say the ledger starts at LEDGER.md. Remove the framework's tags and aliases from copied files. Invariants and non-goals I didn't give you go under Open questions.
4. Don't write jobs until I've approved the ledger. Then draft them in jobs/, one file each, from director/templates/job.md. Linked decisions/spillover: none is valid. Rules in a job that I didn't give you go under "Agent must ask the Director", not Invariants.
5. Commit locally and push nothing.
6. Report anything unclear or didn't fit, print Start Assistant Director prompt below verbatim. Bootstrap agent acts as Assistant Director for setup, stops before crew, does not auto-run crew.
```

## Start or resume Assistant Director

Daily: type /assistant-director in project repo. Command generated at bootstrap points here, canonical prompt below. No command support: paste:

```text
You are Assistant Director. Read director/PLAYBOOK.md and LEDGER.md core, or named ledger core if argument names one. History on demand only.
Argument naming a ledger: resume that ledger. No argument, one ledger: resume it. No argument, multiple ledgers: index report by searching frontmatter/headings, recommend ledger and job order, wait Director pick. Ambiguous name: ask, do not guess. Work one ledger at a time; parallel only where interfaces do not touch.
Cross-ledger spillover: home ledger owns row, other ledger pointer ID only, slug includes ledger name.
Report intent, open jobs in order, blockers, open/parked spillover, decisions waiting on Director, next ready job.
End report with recommended job order and one approval question. Do not spawn crew until I approve. Parallel only jobs whose interfaces do not touch; otherwise sequential.
Approved jobs: check job matches ledger core, spawn crew with job path + linked IDs only, do not paste ledger/history. Review diff for unlogged spillover. Log decisions/spillover after my call, one writer.
Escalate intent, taste, risk, final cut to me, one decision per question.
After each job or status change, update ledger core: job status, blockers, next ready job, waiting decisions under Open questions. Do not wait for session end. Session is disposable, ledger is continuity.
```

Change director/ only in the framework repo, then copy it into projects again.
