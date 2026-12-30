---
tags:
  - howto
  - ai
  - claude-code
aliases:
  - Bootstrap a project with the director framework
---
# Getting started

To start a project, open an agent in its repo, new or existing, and paste:

```text
Bootstrap this project from the Director framework at <framework repo URL>.
Read director/PLAYBOOK.md, director/ASSISTANT-DIRECTOR.md, director-playbook-repo-skeleton.md and director/templates/ first.

1. Before creating anything, ask me for intent: outcome, audience, decision supported, success. Run the upstream gate with me. Don't invent answers.
2. Look at what the repo already has. If it isn't empty, read its AGENTS.md, CLAUDE.md, .claude/, README and contributing docs, and base questions and the ledger on what you find, saying where each fact came from. Then propose the files you'll create or change and wait for my approval. Merge into existing files: add, never overwrite, delete or reword what is there. If something there conflicts with the framework, or a path is already taken, show me and ask.
3. Create the skeleton's project layout: copy director/ and note source commit in AGENTS.md only, format Framework source: <repo> commit <sha>; add AGENTS.md, the CLAUDE.md adapter, LEDGER.md from the template and this platform's role files for crew/fast-crew/scout, each with a model set, and platform Assistant Director commands, e.g. Claude Code .claude/commands/assistant-director.md and .claude/commands/ad.md alias, each a short file saying to read director/ASSISTANT-DIRECTOR.md and follow Start or resume, with ledger argument $ARGUMENTS. Assistant Director is main session, no role file; human picks strongest-reasoning model at session start. In AGENTS.md, say the ledger starts at LEDGER.md. Remove the framework's tags and aliases from copied files. Invariants and non-goals I didn't give you go under Open questions.
4. Don't write jobs until I've approved the ledger. Then draft them in jobs/, one file each, from director/templates/job.md. Linked decisions/spillover: none is valid. Rules in a job that I didn't give you go under "Agent must ask the Director", not Invariants.
5. Commit locally and push nothing.
6. Report anything unclear or didn't fit, and tell me to resume with /assistant-director or /ad. Bootstrap agent acts as Assistant Director for setup, stops before crew, does not auto-run crew.
```

## Start or resume Assistant Director

Daily: /assistant-director or /ad, optionally <ledger-name>, in the project repo. The rules are in director/ASSISTANT-DIRECTOR.md. No command support: paste:

```text
Read director/ASSISTANT-DIRECTOR.md and follow Start or resume. Ledger: <name or none>.
```

## Upgrade an existing project

Change director/ only in the framework repo. To bring a project up to date, open an agent in it and paste:

```text
Upgrade this project to the latest Director framework at <framework repo URL>.
1. Read the Framework source commit in AGENTS.md and the framework's changes since then. Read director/ in the latest version.
2. Propose changes and wait for my approval: director/, the Framework source line, the AGENTS.md and CLAUDE.md framework text, command and role files (adding any that are missing), and ledger and job formats that changed. Keep the project's own content. Move existing entries into new formats; drop none.
3. Apply, remove the framework's tags and aliases from copied files, commit locally, push nothing.
4. Report anything you couldn't carry over.
```
