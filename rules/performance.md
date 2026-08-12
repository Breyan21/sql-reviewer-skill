# Performance rules

Never infer table size, index existence, cardinality, selectivity, query-plan
choice, or workload frequency. Phrase metadata-dependent issues as conditional
and list the evidence needed to confirm them.

## PERF-001 — Unrestricted SELECT star

- IF a `SELECT` projects `*` or `alias.*`.
- THEN emit severity `LOW` with confidence `HIGH` for unnecessary column
  retrieval and result-shape coupling.
- IF supplied schema and usage context prove that large or unused columns are
  retrieved, emit severity `MEDIUM` with confidence `HIGH`.
- Recommend listing only required columns.

Do not claim that the table is large or that the query is slow.

## PERF-002 — Potentially unbounded result set

- IF a top-level `SELECT` has no `LIMIT`, `FETCH`, `TOP`, or equivalent bound.
- AND the supplied context identifies an interactive, preview, API,
  pagination, or batch-size-limited use case.
- THEN emit severity `MEDIUM` with confidence `MEDIUM`.
- IF that usage context is absent, emit `INFO` with confidence `LOW`.
- Recommend an appropriate dialect-specific bound only after the dialect is
  known; otherwise request the dialect.

Do not require a row limit for aggregate queries that necessarily return one
row unless grouping or another construct makes the result unbounded.

## PERF-003 — Leading-wildcard pattern search

- IF a predicate uses `LIKE` or its dialect equivalent with a visible pattern
  beginning with `%` or `_`, such as `LIKE '%text%'`.
- THEN emit severity `MEDIUM` with confidence `MEDIUM`.
- State that ordinary ordered indexes may be unusable for this predicate; do
  not state that no usable index exists.
- Recommend checking the execution plan and considering a dialect-supported
  text-search or specialized index when the workload justifies it.

## PERF-004 — Sort or filter with unknown index support

- IF `ORDER BY`, a selective-looking filter, or a join key is visible.
- AND no schema, index definition, or execution plan is supplied.
- THEN do not report a missing index as fact.
- Emit `INFO` with confidence `LOW` only when the user explicitly requests
  assessment of index support.
- Use the problem text `Index support cannot be verified from the supplied
  context` and list schema/index definitions and the execution plan as
  dependencies.

If metadata proves that no suitable index exists, emit `MEDIUM` with confidence
`HIGH`; do not claim the database will choose the index without a plan.

## PERF-005 — Correlated subquery with repeated outer reference

- IF a subquery references columns from an outer query.
- AND it appears in a row-dependent expression or predicate.
- THEN emit severity `MEDIUM` with confidence `MEDIUM`.
- State that repeated evaluation is possible, not certain.
- Recommend comparing the execution plan with an equivalent join, aggregation,
  or window-function formulation supported by the known dialect.

Do not flag an uncorrelated subquery under this rule. Do not claim a specific
execution strategy without an execution plan.

## PERF-006 — Function applied to a filtered column

- IF a `WHERE` or join predicate applies a function or cast to a column before
  comparison.
- THEN emit severity `MEDIUM` with confidence `MEDIUM`.
- State that the expression may prevent use of an ordinary index on the raw
  column.
- Recommend checking the plan and considering a range predicate, compatible
  data types, or a dialect-supported expression index.

Do not match a function applied only to a constant or parameter.

## PERF-007 — Excessive literal row bound

- IF a top-level row-limit clause contains a positive integer literal greater
  than `1000000`.
- THEN emit severity `INFO` with confidence `HIGH`.
- State that the literal exceeds this skill's review threshold and may not
  provide a practical safeguard; do not claim that the result actually
  contains that many rows.
- Recommend choosing a limit from the consumer's documented capacity and
  pagination or batch requirements.

Treat `1000000` as a review threshold, not a universal safe maximum. Do not
match parameterized or non-literal limits because their runtime value is
unknown.
