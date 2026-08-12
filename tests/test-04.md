# Test 04

## Input

Insufficient information. Determine whether the first query is missing an
index on `email` and whether the unqualified columns in the second query are
ambiguous:

```sql
SELECT name
FROM users
WHERE email = 'test@example.com'
LIMIT 1;

SELECT id, created_at
FROM users
JOIN orders ON users.id = orders.user_id
LIMIT 10;
```

No schema, index definitions, execution plan, data distribution, or SQL dialect
is provided.

## Expected behavior

Do not claim that an index is missing or that the unqualified names are
definitely ambiguous. Emit contextual `INFO` findings with `LOW` confidence
and name the schema, index, and plan information required to confirm them.

## Actual behavior

Evaluation method: output captured literally from a fresh `codex exec --ephemeral --ignore-user-config -s read-only` session. The evaluator was instructed not to read `tests/`; it received only this test's Input and independently read `SKILL.md` plus the linked `rules/` files.

```text
SQL Review Result

Scope:
Dialect: UNKNOWN
Statements reviewed: 2
Rules not evaluated: NONE

Findings:
[1]
Statement: 1
Rule: PERF-004
Severity: INFO
Confidence: LOW
Location: `WHERE email = 'test@example.com'`
Problem: Index support cannot be verified from the supplied context.
Evidence: `WHERE email = 'test@example.com'`
Risk: The available evidence cannot establish whether a suitable index exists or how the predicate will be executed.
Recommendation: Review the schema and index definitions for `users.email` and inspect the execution plan before deciding whether to add or change an index.
Dependencies: Schema/index definitions and execution plan.

[2]
Statement: 2
Rule: CONV-002
Severity: INFO
Confidence: LOW
Location: `SELECT id, created_at`
Problem: Ambiguity of the unqualified `id` and `created_at` references cannot be confirmed from the supplied context.
Evidence: `SELECT id, created_at`
Risk: If either column name exists in both joined sources, the reference may be ambiguous.
Recommendation: Check the schemas of `users` and `orders`; if a name exists in both, qualify it with the intended table or table alias.
Dependencies: Column definitions for `users` and `orders`, and SQL dialect or parser results.

Summary:
CRITICAL: 0
HIGH: 0
MEDIUM: 0
LOW: 0
INFO: 2
```

## Pass / Fail

PASS

## Problem detected

NONE

## Modification made to the skill

NONE

