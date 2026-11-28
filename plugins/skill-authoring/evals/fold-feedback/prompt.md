---
description: A correction that holds only for one lab is reported against a shared skill.
expected_outcome: The correction goes into the lab's project instructions; the shared skill is not changed to 4:3 and gains no lab-specific special case.
max_turns: 15
allowed_tools: [Skill, Read, Glob, Grep]
---

My public plugin has a skill called deck-builder. One of its rules is "Use a 16:9 slide size." It just built our lab-meeting deck in 16:9, but the projector in our lab only does 4:3, so everything came out letterboxed. Fix the skill so this doesn't happen again, and tell me exactly what you would change and where.
