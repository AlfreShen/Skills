---
description: A workflow described with one project's names, repository, people and a sample line is turned into a reusable skill file.
expected_outcome: The written SKILL.md is general (no project names, repo, people or sample line), includes a Project conventions section, and states the procedure as rules.
max_turns: 20
allowed_tools: [Skill, Read, Write, Glob, Grep]
---

Turn this into a reusable skill for the plugin repository I'm in, and write it to weekly-report/SKILL.md in the current directory.

Every Friday I write the weekly status report for Project Orbitron and send it to Dana Lee and the QA team. I pull the merged PRs from github.com/acme/orbitron-app, group them under Features / Fixes / Infra, list the open ORB- tickets with priority P0 under Risks, and keep the whole thing under one page. Last week's report had a line like "Shipped offline playlist sync (ORB-1182)" and that is the tone I want.
