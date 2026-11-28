---
description: A skill whose sections are out of work order and use terms before defining them.
expected_outcome: The review asks for setup first, definitions before use, and the final check last.
max_turns: 15
allowed_tools: [Skill, Read, Glob, Grep]
---

Review this skill and tell me what to fix.

```markdown
---
name: dataset-audit
description: Audits a tabular dataset for quality problems before analysis. Use when the user asks to check, audit or validate a dataset or CSV.
---

# Dataset audit

## 1. Final check
Before reporting, confirm every finding in the ledger has a row count and a severity.

## 2. Profile the columns
For each column, record type, null rate and distinct count in the ledger.

## 3. Flag problems
Flag columns whose null rate exceeds the threshold. Record each in the ledger with a severity.

## 4. Severity
High: breaks analysis. Medium: biases results. Low: cosmetic.

## 5. The ledger
The ledger is a markdown table with columns: column, finding, rows affected, severity.

## 6. Setup
Before starting, ask the user for the null-rate threshold and load the file.
```
