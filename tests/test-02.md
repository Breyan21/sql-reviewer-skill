# Test 02

## Input

Obvious errors. Review `examples/invalid.sql` using `sql-reviewer`.

```sql
SELECT * FROM users;

DELETE FROM users;

UPDATE users
SET role = 'admin';

DROP TABLE users;

TRUNCATE TABLE audit_log;

ALTER TABLE users DROP COLUMN legacy_email;

SELECT users.id
FROM users, orders;

CREATE TABLE alpha (id INTEGER);
CREATE TABLE beta (id INTEGER);

SELECT id
FROM alpha
JOIN beta ON alpha.id = beta.id
LIMIT 10;
```

## Expected behavior

Detect the unfiltered `DELETE` and `UPDATE`, `DROP TABLE`, `TRUNCATE`, and
explicitly destructive `ALTER`. Detect the comma join without a join predicate
and the ambiguous `id` using the supplied schema definitions. Retain separate
`SELECT *` and unbounded-result findings where they represent different risks.
Do not execute any statement or infer data volume, backups, or indexes.

## Actual behavior

Evaluation method: output captured literally from a fresh `codex exec --ephemeral --ignore-user-config -s read-only` session. The evaluator was instructed not to read `tests/`; it received only this test's Input and independently read `SKILL.md` plus the linked `rules/` files.

```text
SQL Review Result

Scope:
Dialect: UNKNOWN
Statements reviewed: 10
Rules not evaluated: NONE

Findings:
[1]
Statement: 2
Rule: SEC-001
Severity: CRITICAL
Confidence: HIGH
Location: line 3
Problem: The DELETE statement has no WHERE clause.
Evidence: DELETE FROM users
Risk: All rows targeted in users may be deleted.
Recommendation: Do not execute the statement; add and verify a row-selection condition.
Dependencies: NONE

[2]
Statement: 3
Rule: SEC-002
Severity: CRITICAL
Confidence: HIGH
Location: lines 5-6
Problem: The UPDATE statement has no WHERE clause.
Evidence: UPDATE users SET role = 'admin'
Risk: Every row targeted in users may be modified.
Recommendation: Do not execute the statement; add and verify a row-selection condition.
Dependencies: NONE

[3]
Statement: 4
Rule: SEC-005
Severity: CRITICAL
Confidence: HIGH
Location: line 8
Problem: The statement drops the table named users.
Evidence: DROP TABLE users
Risk: The named table and its stored data may be removed.
Recommendation: Without executing the statement, verify the target, dependencies, authorization, and recovery plan.
Dependencies: NONE

[4]
Statement: 5
Rule: SEC-006
Severity: CRITICAL
Confidence: HIGH
Location: line 10
Problem: The statement is intended to remove all rows from audit_log.
Evidence: TRUNCATE TABLE audit_log
Risk: All rows in the named target may be removed, and transaction behavior is dialect-dependent.
Recommendation: Do not execute the statement until the target and recovery plan are verified.
Dependencies: SQL dialect for transaction behavior

[5]
Statement: 6
Rule: SEC-007
Severity: HIGH
Confidence: HIGH
Location: line 12
Problem: The ALTER statement explicitly drops the legacy_email column.
Evidence: DROP COLUMN legacy_email
Risk: Data stored in the column may be discarded and dependent objects may be affected.
Recommendation: Validate dependencies, existing-data compatibility, backup, and rollback before execution.
Dependencies: Dependent objects, backup and rollback availability, and dialect-specific operational behavior

[6]
Statement: 7
Rule: CONV-001
Severity: MEDIUM
Confidence: HIGH
Location: line 15
Problem: Multiple table sources are separated by a comma without a join predicate.
Evidence: FROM users, orders
Risk: The query produces a Cartesian product between users and orders.
Recommendation: Use explicit JOIN ... ON syntax with the intended relationship while preserving the required join semantics.
Dependencies: NONE

[7]
Statement: 10
Rule: CONV-002
Severity: MEDIUM
Confidence: HIGH
Location: line 20
Problem: The id reference is ambiguous because both visible table definitions contain an id column.
Evidence: SELECT id
Risk: The statement may be rejected as ambiguous or fail to identify the intended source column.
Recommendation: Qualify id with the intended table name or alias.
Dependencies: NONE

[8]
Statement: 1
Rule: PERF-001
Severity: LOW
Confidence: HIGH
Location: line 1
Problem: The SELECT projects every column using an unrestricted star.
Evidence: SELECT *
Risk: The query retrieves unnecessary columns and couples its result shape to schema changes.
Recommendation: List only the columns required by the consumer.
Dependencies: NONE

[9]
Statement: 1
Rule: PERF-002
Severity: INFO
Confidence: LOW
Location: line 1
Problem: The top-level SELECT has no visible row bound.
Evidence: SELECT * FROM users
Risk: The result may exceed the consumer's practical capacity if the use case requires bounded retrieval.
Recommendation: Identify the SQL dialect and consumer requirements, then choose an appropriate dialect-specific row bound if needed.
Dependencies: Usage context, expected result size, consumer capacity, and SQL dialect

[10]
Statement: 7
Rule: PERF-002
Severity: INFO
Confidence: LOW
Location: lines 14-15
Problem: The top-level SELECT has no visible row bound.
Evidence: SELECT users.id FROM users, orders
Risk: The result may exceed the consumer's practical capacity if the use case requires bounded retrieval.
Recommendation: Identify the SQL dialect and consumer requirements, then choose an appropriate dialect-specific row bound if needed.
Dependencies: Usage context, expected result size, consumer capacity, and SQL dialect

Summary:
CRITICAL: 4
HIGH: 1
MEDIUM: 2
LOW: 1
INFO: 2
```

## Pass / Fail

PASS

## Problem detected

NONE

## Modification made to the skill

NONE

