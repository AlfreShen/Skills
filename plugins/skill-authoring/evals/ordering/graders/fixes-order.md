---
type: llm
weight: 2
---
PASS if the review points out at least two of these three problems and proposes a reordering that fixes them: (1) the setup step (asking for the threshold, loading the file) comes last but must happen first; (2) "ledger" and/or "severity" are used before the sections that define them; (3) the final check is placed first instead of last.
FAIL if the review mentions fewer than two of these, or does not propose a corrected order.
