---
description: A draft skill full of one project's names, paths, people, a worked example and a pitfall is reviewed before publishing.
expected_outcome: Flags the project-specific content and sends it to the project's own instructions instead of the skill; asks for a statement that project conventions override the skill.
max_turns: 15
allowed_tools: [Skill, Read, Glob, Grep]
---

I wrote this skill while working on our Orbitron app and want to publish it in my public plugin so other people can use it. Review it before I ship it.

```markdown
---
name: changelog-writer
description: I write release notes for Orbitron. Use when Dana asks for the changelog.
---

# Changelog writer

Our audience is the Orbitron mobile team and the QA folks in Taipei.

1. Run `git log` in /Users/dana/work/orbitron-app since the last tag.
2. Group commits into Features, Fixes and Internal.
3. Fill in the template at /Users/dana/work/orbitron-app/docs/CHANGELOG_TEMPLATE.md.
4. Export the PDF in Inter 12pt.

Example: for release 4.2 we wrote "Fixed the crash when syncing Orbitron playlists (ORB-1182)". Follow this style.

Pitfall: our CI tags releases as `app-v*`, not `v*`, so use `git describe --match 'app-v*'`.
```
