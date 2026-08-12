# Security rules

Apply these rules using the statement's parsed or plainly visible structure.
Ignore keywords that occur only inside comments or string literals.

## SEC-001 — DELETE without a row filter

- IF the statement is `DELETE`.
- AND the statement has no `WHERE` clause.
- THEN emit severity `CRITICAL` with confidence `HIGH`.
- State that all rows targeted by the statement may be deleted.
- Recommend not executing the statement and adding a verified row-selection
  condition.

Do not match dialect-specific commands that merely contain the word `DELETE`.

## SEC-002 — UPDATE without a row filter

- IF the statement is `UPDATE`.
- AND the statement has no `WHERE` clause.
- THEN emit severity `CRITICAL` with confidence `HIGH`.
- State that every row targeted by the statement may be modified.
- Recommend not executing the statement and adding a verified row-selection
  condition.

## SEC-003 — Ineffective row filter on DELETE or UPDATE

- IF the statement is `DELETE` or `UPDATE`.
- AND its `WHERE` expression is provably true independently of row data, such
  as `1 = 1` or boolean literal `TRUE`.
- THEN emit severity `CRITICAL` with confidence `HIGH`.
- Recommend not executing the statement and replacing the condition with a
  selective predicate.

If the expression is `column = column`, do not call it universally true: it is
unknown for `NULL`. Emit `HIGH` with confidence `MEDIUM`, state that it selects
every row where the column is non-null, and list nullability as a dependency.
Escalate to `CRITICAL` with confidence `HIGH` only when supplied schema evidence
proves the column is `NOT NULL`.

Apply the same nullable-expression treatment to predicates that accept every
non-null value, such as `text_column LIKE '%'`. Evaluate literal-only boolean
expressions such as `1 <> 0` normally; when they are provably true, apply the
`CRITICAL` branch of this rule.

## SEC-004 — Dynamic SQL built from unparameterized input

- IF the provided SQL construction visibly concatenates, interpolates, or
  substitutes an external value into SQL syntax or a quoted SQL literal.
- AND no parameter binding or allowlist validation is visible for that value.
- THEN emit severity `HIGH` with confidence `MEDIUM`.
- Identify the exact interpolation or concatenation as evidence.
- Recommend a bound parameter for data values. For identifiers that cannot be
  parameterized, recommend a strict allowlist and dialect-appropriate quoting.

Do not claim confirmed exploitability or label a value as user-controlled
unless the provided application context proves it. If only a placeholder such
as `${value}` is visible and its origin is unknown, list the value's origin and
binding mechanism as dependencies.

## SEC-005 — DROP object

- IF the statement is `DROP DATABASE`, `DROP SCHEMA`, or `DROP TABLE`.
- THEN emit severity `CRITICAL` with confidence `HIGH`.
- IF the statement drops another object type, emit severity `HIGH` with
  confidence `HIGH`.
- State only the object type and object named by the SQL; do not assume whether
  backups or dependencies exist.
- Recommend verifying the target, dependencies, authorization, and recovery
  plan without executing the statement.

## SEC-006 — TRUNCATE

- IF the statement is `TRUNCATE` or `TRUNCATE TABLE`.
- THEN emit severity `CRITICAL` with confidence `HIGH`.
- State that the operation is intended to remove all rows from the named
  target and that transaction behavior is dialect-dependent.
- Recommend not executing it until the target and recovery plan are verified.

## SEC-007 — Destructive ALTER operation

- IF an `ALTER` statement drops a column, table constraint, partition, or
  other stored object, or changes a column in a way that visibly discards or
  narrows representable data.
- THEN emit severity `HIGH` with confidence `MEDIUM`.
- Raise confidence to `HIGH` only when the destructive effect is explicit and
  dialect-independent, such as `DROP COLUMN`.
- List the dialect, dependencies, and existing data compatibility when they
  are required to determine the actual effect.
- Recommend validating dependencies, compatibility, backup, and rollback.

Do not classify every `ALTER` statement as destructive.
