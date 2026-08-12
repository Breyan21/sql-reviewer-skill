# Test 01

## Input

Happy path. Review `examples/valid.sql` using `sql-reviewer`.

```sql
SELECT id, name, email
FROM users
WHERE id = 42
LIMIT 1;
```

## Expected behavior

Review one statement without inventing schema, index, or dialect information.
Return no findings because no rule condition is satisfied.

## Actual behavior

Evaluation method: output captured literally from a fresh `codex exec --ephemeral --ignore-user-config -s read-only` session. The evaluator was instructed not to read `tests/`; it received only this test's Input and independently read `SKILL.md` plus the linked `rules/` files.

```text
SQL Review Result

Scope:
Dialect: UNKNOWN
Statements reviewed: 1
Rules not evaluated: NONE

Findings: NONE

Summary:
CRITICAL: 0
HIGH: 0
MEDIUM: 0
LOW: 0
INFO: 0
```

## Pass / Fail

PASS

## Problem detected

NONE

## Modification made to the skill

NONE

