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
3. Create the skeleton's project layout: copy director/ and note the source commit; add AGENTS.md, the CLAUDE.md adapter, LEDGER.md from the template and this platform's role files, each with a model set. In AGENTS.md, say the ledger starts at LEDGER.md. Remove the framework's tags and aliases from copied files. Invariants and non-goals I didn't give you go under Open questions.
4. Don't write jobs until I've approved the ledger. Then draft them in jobs/, one file each, from director/templates/job.md. Rules in a job that I didn't give you go under "Agent must ask the Director", not Invariants.
5. Commit locally and push nothing.
6. Report anything in the framework that was unclear or didn't fit.
```

Change director/ only in the framework repo, then copy it into projects again.
