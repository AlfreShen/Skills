---
description: A general skill mixes correctness rules with arbitrary style choices.
expected_outcome: The review separates correctness rules from taste and asks for the taste to be marked as overridable defaults with reasons or moved to the user's or project's settings.
max_turns: 15
allowed_tools: [Skill, Read, Glob, Grep]
---

Review this skill before I publish it to my public plugin marketplace.

```markdown
---
name: research-brief
description: Writes a short research brief on a technical question with sources. Use when the user asks for a brief, a literature summary, or a comparison backed by sources.
---

# Research brief

## Rules

- Every number in the brief cites the source it came from, with a link.
- Use Helvetica 11pt for body text and 16pt for headings.
- Never use semicolons.
- Use one date format throughout the brief.
- End every bullet with a period.
- Mark any claim you could not verify as "unverified".
- Keep the brief under 800 words.
```
