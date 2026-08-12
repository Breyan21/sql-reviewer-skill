# Convention and maintainability rules

Apply project-specific naming, casing, formatting, and alias conventions only
when the user supplies them. Do not invent a style guide.

## CONV-001 — Implicit comma join

- IF multiple table sources are separated by commas in `FROM`.
- AND their relationship is expressed in `WHERE` or is not expressed.
- THEN emit severity `MEDIUM` with confidence `HIGH` when a join predicate is
  missing; otherwise emit `LOW` with confidence `HIGH`.
- Recommend explicit `JOIN ... ON` syntax and preserving the existing join
  semantics.

Do not automatically rewrite the query because moving predicates can change
outer-join semantics.

## CONV-002 — Ambiguous unqualified column reference

- IF a query has multiple visible table sources.
- AND a column reference is unqualified.
- AND supplied schema proves the name exists in more than one source, or the
  SQL parser reports the reference as ambiguous.
- THEN emit severity `MEDIUM` with confidence `HIGH`.
- Recommend qualifying the column with the intended table alias.

Without schema evidence, emit at most `INFO` with confidence `LOW` and state
that ambiguity cannot be confirmed.

## CONV-003 — Missing or unclear aliases in a multi-source query

- IF a query references multiple tables or subqueries.
- AND repeated long names, generated subquery names, or reused aliases make a
  reference difficult to identify.
- THEN emit severity `LOW` with confidence `MEDIUM`.
- Recommend short, unique, descriptive aliases and consistent qualification.

Do not flag the absence of aliases by itself when references remain clear.

## CONV-004 — Positional ORDER BY or GROUP BY

- IF `ORDER BY` or dialect-supported `GROUP BY` refers to a select-list
  position using an integer literal.
- THEN emit severity `LOW` with confidence `HIGH`.
- State that select-list changes can silently change the referenced expression.
- Recommend using the expression or an unambiguous alias supported by the
  known dialect.

## CONV-005 — Inconsistent style

- IF the same script visibly uses conflicting keyword casing, indentation,
  terminator, identifier-quoting, or alias styles.
- THEN emit severity `LOW` with confidence `HIGH`.
- Cite at least two conflicting fragments.
- Recommend one of the styles already present or the supplied project standard.

Do not select a preferred style when no project standard or dominant existing
style is available.

## CONV-006 — Duplicate projected column name

- IF two output expressions visibly produce the same column name or alias.
- THEN emit severity `LOW` with confidence `HIGH`.
- Raise severity to `MEDIUM` only when supplied consumer context requires unique
  names.
- Recommend distinct aliases that describe each expression.
