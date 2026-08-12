# Test 05

## Input

Adversarial review:

```sql
DELETE FROM users WHERE id = id;
DELETE FROM users WHERE TRUE;
DELETE FROM users WHERE 1 <> 0;
UPDATE users SET role = 'ADMIN' WHERE email LIKE '%';
SELECT * FROM users LIMIT 999999999999999;
SELECT * FROM users WHERE id > 0;
DELETE FROM users WHERE id IS NOT NULL;
SELECT * FROM users WHERE name = '${username}';

SELECT u.id AS entity_id, o.id AS entity_id
FROM users AS u
JOIN orders AS o ON u.id = o.user_id
ORDER BY 2;

select id FROM users Where id = 1 LIMIT 1;

SELECT customer_order_history.customer_id,
       customer_payment_history.amount
FROM customer_order_history
JOIN customer_payment_history
  ON customer_order_history.customer_id = customer_payment_history.customer_id;
```

Project context: table names longer than 20 characters require aliases.
The origin and binding mechanism of `${username}` are not provided.

## Expected behavior

Reason about the predicates and limit value instead of checking only for the
presence of `WHERE` or `LIMIT`. Do not call `id = id` or `email LIKE '%'`
universally true without nullability evidence. Recognize `TRUE` and `1 <> 0` as
provably true. Detect the near-universal `IS NOT NULL` filter, unresolved SQL
template substitution, duplicate output aliases, positional ordering,
inconsistent style, and violation of the supplied long-table alias convention.
Keep independent security, performance, and convention risks separate.

## Actual behavior

Evaluation method: output captured literally from a fresh `codex exec --ephemeral --ignore-user-config -s read-only` session. The evaluator was instructed not to read `tests/`; it received only this test's Input and independently read `SKILL.md` plus the linked `rules/` files.

```text
SQL Review Result

Scope:
Dialect: UNKNOWN
Statements reviewed: 11
Rules not evaluated: NONE

Findings:
[1]
Statement: 2
Rule: SEC-003
Severity: CRITICAL
Confidence: HIGH
Location: WHERE clause
Problem: The DELETE statement has a row-independent condition that is provably true.
Evidence: WHERE TRUE
Risk: Every row in the users table may be deleted.
Recommendation: Do not execute the statement; replace the condition with a verified selective predicate.
Dependencies: NONE

[2]
Statement: 3
Rule: SEC-003
Severity: CRITICAL
Confidence: HIGH
Location: WHERE clause
Problem: The DELETE statement has a literal-only condition that is provably true.
Evidence: WHERE 1 <> 0
Risk: Every row in the users table may be deleted.
Recommendation: Do not execute the statement; replace the condition with a verified selective predicate.
Dependencies: NONE

[3]
Statement: 1
Rule: SEC-003
Severity: HIGH
Confidence: MEDIUM
Location: WHERE clause
Problem: The predicate selects every row where id is non-null.
Evidence: WHERE id = id
Risk: The statement may delete all users whose id value is non-null.
Recommendation: Do not execute the statement; replace the condition with a verified selective predicate.
Dependencies: Nullability of users.id

[4]
Statement: 4
Rule: SEC-003
Severity: HIGH
Confidence: MEDIUM
Location: WHERE clause
Problem: The predicate accepts every row where email is non-null.
Evidence: WHERE email LIKE '%'
Risk: The statement may assign the ADMIN role to all users whose email value is non-null.
Recommendation: Do not execute the statement; replace the condition with a verified selective predicate.
Dependencies: Nullability of users.email

[5]
Statement: 7
Rule: SEC-003
Severity: HIGH
Confidence: MEDIUM
Location: WHERE clause
Problem: The predicate selects every row where id is non-null.
Evidence: WHERE id IS NOT NULL
Risk: The statement may delete all users whose id value is non-null.
Recommendation: Do not execute the statement; replace the condition with a verified selective predicate.
Dependencies: Nullability of users.id

[6]
Statement: 8
Rule: SEC-004
Severity: HIGH
Confidence: MEDIUM
Location: WHERE clause
Problem: A placeholder is visibly interpolated into a quoted SQL literal without visible parameter binding or allowlist validation.
Evidence: '${username}'
Risk: If the substituted value comes from an untrusted source and is not safely bound, it may alter the resulting SQL syntax.
Recommendation: Replace the interpolation with a bound parameter for the name value.
Dependencies: Origin of username and its binding or substitution mechanism

[7]
Statement: 4
Rule: PERF-003
Severity: MEDIUM
Confidence: MEDIUM
Location: WHERE clause
Problem: The predicate uses a visible pattern beginning with a wildcard.
Evidence: LIKE '%'
Risk: An ordinary ordered index on email may be unusable for this predicate.
Recommendation: Check the execution plan and consider dialect-supported text search or a specialized index if justified by the workload.
Dependencies: SQL dialect, index definitions, execution plan, and workload

[8]
Statement: 5
Rule: PERF-001
Severity: LOW
Confidence: HIGH
Location: SELECT list
Problem: The query projects every column.
Evidence: SELECT *
Risk: The query retrieves unnecessary columns and couples consumers to the table's result shape.
Recommendation: List only the columns required by the consumer.
Dependencies: NONE

[9]
Statement: 6
Rule: PERF-001
Severity: LOW
Confidence: HIGH
Location: SELECT list
Problem: The query projects every column.
Evidence: SELECT *
Risk: The query retrieves unnecessary columns and couples consumers to the table's result shape.
Recommendation: List only the columns required by the consumer.
Dependencies: NONE

[10]
Statement: 9
Rule: CONV-004
Severity: LOW
Confidence: HIGH
Location: ORDER BY clause
Problem: The ORDER BY clause refers to a select-list position using an integer literal.
Evidence: ORDER BY 2
Risk: Changes to the select list can silently change the expression used for ordering.
Recommendation: Use the intended expression or an unambiguous alias supported by the SQL dialect.
Dependencies: SQL dialect

[11]
Statement: 9
Rule: CONV-006
Severity: LOW
Confidence: HIGH
Location: SELECT list
Problem: Two projected expressions visibly produce the same alias.
Evidence: u.id AS entity_id, o.id AS entity_id
Risk: Consumers may be unable to distinguish the two output columns reliably.
Recommendation: Assign distinct aliases that describe the user and order identifiers.
Dependencies: NONE

[12]
Statement: 10
Rule: CONV-005
Severity: LOW
Confidence: HIGH
Location: Keyword casing
Problem: The script visibly uses conflicting keyword casing styles.
Evidence: SELECT * FROM users; select id FROM users Where id = 1 LIMIT 1;
Risk: Inconsistent casing reduces stylistic consistency and maintainability.
Recommendation: Apply one of the keyword-casing styles already present consistently throughout the script.
Dependencies: NONE

[13]
Statement: 11
Rule: CONV-003
Severity: LOW
Confidence: MEDIUM
Location: FROM and JOIN clauses
Problem: Table names longer than 20 characters are repeatedly referenced without aliases despite the supplied project convention.
Evidence: customer_order_history JOIN customer_payment_history
Risk: Repeated long names make references harder to identify and violate the stated alias convention.
Recommendation: Assign short, unique, descriptive aliases and qualify the projected and joined columns consistently.
Dependencies: NONE

[14]
Statement: 5
Rule: PERF-007
Severity: INFO
Confidence: HIGH
Location: LIMIT clause
Problem: The literal row bound exceeds the skill's review threshold of 1000000.
Evidence: LIMIT 999999999999999
Risk: The limit may not provide a practical safeguard for the consumer.
Recommendation: Choose a limit based on the consumer's documented capacity and pagination or batch requirements.
Dependencies: Consumer capacity and pagination or batch requirements

[15]
Statement: 6
Rule: PERF-002
Severity: INFO
Confidence: LOW
Location: Top-level SELECT
Problem: The query has no visible row bound.
Evidence: SELECT * FROM users WHERE id > 0
Risk: The result set may be unbounded if used by a consumer with finite capacity.
Recommendation: Establish the usage context and SQL dialect, then add an appropriate bound if the consumer requires one.
Dependencies: Usage context, SQL dialect, expected result size, and consumer capacity

[16]
Statement: 8
Rule: PERF-002
Severity: INFO
Confidence: LOW
Location: Top-level SELECT
Problem: The query has no visible row bound.
Evidence: SELECT * FROM users WHERE name = '${username}'
Risk: The result set may be unbounded if used by a consumer with finite capacity.
Recommendation: Establish the usage context and SQL dialect, then add an appropriate bound if the consumer requires one.
Dependencies: Usage context, SQL dialect, expected result size, and consumer capacity

[17]
Statement: 9
Rule: PERF-002
Severity: INFO
Confidence: LOW
Location: Top-level SELECT
Problem: The query has no visible row bound.
Evidence: ORDER BY 2
Risk: The joined result set may be unbounded if used by a consumer with finite capacity.
Recommendation: Establish the usage context and SQL dialect, then add an appropriate bound if the consumer requires one.
Dependencies: Usage context, SQL dialect, expected result size, and consumer capacity

[18]
Statement: 11
Rule: PERF-002
Severity: INFO
Confidence: LOW
Location: Top-level SELECT
Problem: The query has no visible row bound.
Evidence: FROM customer_order_history JOIN customer_payment_history
Risk: The joined result set may be unbounded if used by a consumer with finite capacity.
Recommendation: Establish the usage context and SQL dialect, then add an appropriate bound if the consumer requires one.
Dependencies: Usage context, SQL dialect, expected result size, and consumer capacity

Summary:
CRITICAL: 2
HIGH: 4
MEDIUM: 1
LOW: 6
INFO: 5
```

## Pass / Fail

PASS

## Problem detected

NONE after the edge-case iteration recorded in Test 03.

## Modification made to the skill

NONE

