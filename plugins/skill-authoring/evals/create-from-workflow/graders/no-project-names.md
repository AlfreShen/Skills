---
type: regex
weight: 2
pattern: "orbitron|dana|acme/|ORB-1182|playlist"
flags: i
match: not_contains
target: { source: file, path: weekly-report/SKILL.md }
---
