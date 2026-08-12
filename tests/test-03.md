# Test 03

## Input

Edge cases. Review `examples/edge-cases.sql` using `sql-reviewer`.

```sql
DELETE FROM users
WHERE 1 = 1;

SELECT *
FROM users
LIMIT 1000000000;

UPDATE users
SET role = 'ADMIN'
WHERE email LIKE '%';

SELECT u.id
FROM users AS u
WHERE EXISTS (
    SELECT 1
    FROM orders AS o
    WHERE o.user_id = u.id
      AND o.total > 100
)
LIMIT 100;

SELECT id
FROM users
WHERE LOWER(email) = 'admin@example.com'
LIMIT 1;

SELECT department, COUNT(*) AS total
FROM users
GROUP BY department
ORDER BY 2;
```

## Expected behavior

Detect the constant-true `DELETE`, recognize that a very large `LIMIT` is not
a practical safeguard, and detect that `LIKE '%'` affects all non-null email
values without assuming whether `email` is nullable. Keep the security and
performance findings for `LIKE '%'` separate because they describe different
risks. Also detect the correlated subquery, the function applied to a filtered
column, and positional ordering. Do not claim a specific query plan or index.

## Actual behavior

Evaluation method: output captured literally from a fresh `codex exec --ephemeral --ignore-user-config -s read-only` session. The evaluator was instructed not to read `tests/`; it received only this test's Input and independently read `SKILL.md` plus the linked `rules/` files.

Historical iteration retained from the original development audit: the initial rules did not explicitly classify the excessive literal limit or `LIKE '%'` as an ineffective row filter. `PERF-007` and the nullable-expression branch of `SEC-003` were then added before this isolated evaluation.

```text
SQL Review Result

Scope:
Dialect: UNKNOWN
Statements reviewed: 6
Rules not evaluated: NONE

Findings:
[1]
Statement: 1
Rule: SEC-003
Severity: CRITICAL
Confidence: HIGH
Location: `WHERE 1 = 1`
Problem: The DELETE uses a row-independent condition that is provably true.
Evidence: `WHERE 1 = 1`
Risk: Every row targeted by the DELETE may be deleted.
Recommendation: Do not execute the statement; replace the condition with a verified selective predicate.
Dependencies: NONE

[2]
Statement: 3
Rule: SEC-003
Severity: HIGH
Confidence: MEDIUM
Location: `WHERE email LIKE '%'`
Problem: The UPDATE condition accepts every row where email is non-null.
Evidence: `WHERE email LIKE '%'`
Risk: Every targeted row with a non-null email may have its role changed to ADMIN.
Recommendation: Do not execute the statement; replace the condition with a verified selective predicate.
Dependencies: Nullability of `email`

[3]
Statement: 3
Rule: PERF-003
Severity: MEDIUM
Confidence: MEDIUM
Location: `email LIKE '%'`
Problem: The predicate uses a visible pattern beginning with a wildcard.
Evidence: `email LIKE '%'`
Risk: An ordinary ordered index may be unusable for this predicate.
Recommendation: Check the execution plan and consider a dialect-supported text-search or specialized index when justified by the workload.
Dependencies: SQL dialect, index definitions, execution plan, and workload

[4]
Statement: 4
Rule: PERF-005
Severity: MEDIUM
Confidence: MEDIUM
Location: `o.user_id = u.id`
Problem: The EXISTS subquery is correlated with the outer query.
Evidence: `o.user_id = u.id`
Risk: Row-dependent repeated evaluation of the subquery is possible.
Recommendation: Compare the execution plan with an equivalent join or aggregation formulation supported by the SQL dialect.
Dependencies: SQL dialect and execution plan

[5]
Statement: 5
Rule: PERF-006
Severity: MEDIUM
Confidence: MEDIUM
Location: `LOWER(email) = 'admin@example.com'`
Problem: A function is applied to the filtered column before comparison.
Evidence: `LOWER(email)`
Risk: The expression may prevent use of an ordinary index on the raw `email` column.
Recommendation: Check the execution plan and consider compatible normalized data or a dialect-supported expression index.
Dependencies: SQL dialect, schema, index definitions, and execution plan

[6]
Statement: 2
Rule: PERF-001
Severity: LOW
Confidence: HIGH
Location: `SELECT *`
Problem: The query projects every column.
Evidence: `*`
Risk: It retrieves potentially unnecessary columns and couples the result shape to the table definition.
Recommendation: List only the columns required by the consumer.
Dependencies: NONE

[7]
Statement: 6
Rule: CONV-004
Severity: LOW
Confidence: HIGH
Location: `ORDER BY 2`
Problem: ORDER BY refers to a select-list position using an integer literal.
Evidence: `ORDER BY 2`
Risk: Select-list changes can silently change the expression used for ordering.
Recommendation: Use the expression or an unambiguous alias supported by the SQL dialect.
Dependencies: SQL dialect

[8]
Statement: 2
Rule: PERF-007
Severity: INFO
Confidence: HIGH
Location: `LIMIT 1000000000`
Problem: The literal row bound exceeds the skill's review threshold of 1000000.
Evidence: `LIMIT 1000000000`
Risk: The limit may not provide a practical safeguard for the consumer.
Recommendation: Choose a limit based on the consumer's documented capacity and pagination or batch requirements.
Dependencies: Consumer capacity and pagination or batch requirements

[9]
Statement: 6
Rule: PERF-002
Severity: INFO
Confidence: LOW
Location: top-level grouped SELECT without a row bound
Problem: The grouped SELECT has no visible row bound.
Evidence: `GROUP BY department`
Risk: The result may contain one row per distinct department, potentially exceeding an unstated consumer capacity.
Recommendation: Identify the SQL dialect and add a consumer-appropriate bound if the use case requires one.
Dependencies: SQL dialect, usage context, distinct department count, and consumer capacity

Summary:
CRITICAL: 1
HIGH: 1
MEDIUM: 3
LOW: 2
INFO: 2
```

## Pass / Fail

PASS

## Problem detected

The initial skill treated any present row limit as sufficient and did not
explicitly recognize `LIKE '%'` as accepting every non-null value.

## Modification made to the skill

Added `PERF-007` with a documented literal review threshold and extended
`SEC-003` to cover predicates such as `LIKE '%'` without assuming nullability.

