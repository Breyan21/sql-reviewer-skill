---
name: sql-reviewer
description: Statically review SQL statements, scripts, and schema definitions for security, performance, maintainability, and convention issues. Use when SQL is provided and the user requests a technical review, risk assessment, or identification of SQL security or performance problems. Do not use to execute SQL, access a live database, review application code that contains no SQL, or make dialect-specific conclusions when the SQL dialect is unknown.
---

## Purpose

Analyze SQL statements and scripts through static review to identify security,
performance, maintainability, and convention issues.

Produce structured findings and actionable recommendations. Do not execute the
SQL, modify it automatically, or claim runtime behavior that cannot be
established from the provided SQL and context. When a conclusion depends on
missing information—such as the SQL dialect, database schema, indexes,
constraints, data volume, or execution plan—state the dependency explicitly
instead of inferring it.

## When to activate

Activate when both conditions are satisfied:

1. The input contains SQL statements, SQL scripts, SQL schema definitions, or
   an identifiable SQL fragment.
2. The user requests technical review, risk identification, or analysis of
   security, performance, maintainability, or conventions.

Treat a request to review SQL embedded in application code as in scope, but
review only the SQL construction and resulting SQL behavior. Do not generalize
the review to unrelated application code.

## When NOT to activate

Do not activate when any of these conditions applies:

- The input contains no SQL or identifiable SQL fragment.
- The user requests SQL execution rather than static review.
- Completing the request requires access to a live database.
- The request concerns application code without SQL.
- The requested conclusion is dialect-specific and neither the SQL nor the
  supplied context identifies the dialect.

Apply exclusions before activation criteria. If a portable review remains
possible but the dialect is unknown, review only dialect-independent behavior
and label dialect-dependent checks as `NOT_EVALUATED`; do not reject the entire
review.

## Review procedure

1. Split the input into statements without changing their text. If statement
   boundaries are ambiguous, report the ambiguity and review only boundaries
   that can be established safely.
2. Determine the SQL dialect only from explicit user context or unambiguous
   syntax. Otherwise record `Dialect: UNKNOWN`.
3. Load and apply [security rules](rules/security.md), [performance rules](rules/performance.md),
   and [convention rules](rules/conventions.md) to every statement.
4. Emit a finding only when all conditions in a rule are satisfied. Do not
   treat unavailable metadata as evidence that a condition is satisfied.
5. Keep separate findings when one statement matches multiple rules and the
   rules describe different problems or risks. When multiple rules describe
   the same problem from the same evidence, emit one finding using the highest
   severity. Break equal-severity ties by the lexicographically lowest rule ID.
   Order findings by severity, then statement number, then rule identifier.
6. Return the required output format. Do not execute, rewrite, or apply a
   recommendation unless the user makes a separate request to rewrite SQL.

Use this severity precedence for sorting and conflict resolution:
`CRITICAL > HIGH > MEDIUM > LOW > INFO`.

## Deterministic and contextual decisions

Treat keyword and clause presence, statement type, literal constant
expressions, explicit operators, projected `*`, and literal row-limit values as
deterministic only when they are visible in the SQL and unambiguous under the
known dialect.

Treat expected row count, table size, index suitability, data distribution,
query-plan choice, identifier clarity, operational impact, and workload as
contextual. Evaluate them only from supplied schema, statistics, execution
plans, project conventions, or user context. Otherwise report the dependency
or do not evaluate the rule, as that rule directs.

## Severity levels

- `CRITICAL`: The SQL can directly cause broad or irreversible data loss, or
  exposes a directly evidenced severe security vulnerability.
- `HIGH`: The SQL presents a serious security, integrity, availability, or
  performance risk, but the most severe outcome is conditional or narrower.
- `MEDIUM`: The SQL presents a significant correctness, efficiency, or
  maintainability problem that is not immediately destructive.
- `LOW`: The SQL presents a minor maintainability, clarity, or convention
  problem with limited operational impact.
- `INFO`: The review identifies contextual advice, an unverified possibility,
  or a check that requires information not supplied.

Use the severity assigned by the matched rule. Do not increase severity based
on assumed table size, index state, data sensitivity, traffic, or privileges.
Reduce severity when a rule explicitly requires doing so because evidence is
missing.

## Confidence levels

- `HIGH`: The finding follows directly from visible SQL syntax and does not
  depend on missing context.
- `MEDIUM`: The visible SQL supports the finding, but its impact depends on
  stated missing context.
- `LOW`: The finding is a plausible concern that requires schema, index,
  workload, dialect, or application-flow evidence to confirm.

Confidence expresses evidentiary certainty, not impact. Never use confidence
as a substitute for severity.

## Output format

Return exactly these top-level sections:

```text
SQL Review Result

Scope:
Dialect: <dialect-or-UNKNOWN>
Statements reviewed: <integer>
Rules not evaluated: <rule IDs and reason, or NONE>

Findings:
[<finding number>]
Statement: <statement number>
Rule: <rule ID>
Severity: <CRITICAL|HIGH|MEDIUM|LOW|INFO>
Confidence: <HIGH|MEDIUM|LOW>
Location: <line/fragment, or UNKNOWN>
Problem: <one factual sentence>
Evidence: <exact SQL fragment>
Risk: <consequence supported by the evidence>
Recommendation: <specific non-executing remediation>
Dependencies: <missing facts that affect the conclusion, or NONE>

Summary:
CRITICAL: <count>
HIGH: <count>
MEDIUM: <count>
LOW: <count>
INFO: <count>
```

Repeat the finding block for each finding. If no rule matches, write
`Findings: NONE` and use zero for every summary count. Quote only the shortest
SQL fragment necessary as evidence. Use `UNKNOWN`, `NONE`, or `NOT_EVALUATED`
instead of inventing a value.
