# SQL Reviewer Skill

`sql-reviewer` is an academic Codex skill for static technical review of SQL
statements, scripts, schema definitions, and identifiable SQL embedded in
application code.

It analyzes security, performance, maintainability, and convention risks. It
produces structured findings with a rule ID, severity, confidence, evidence,
risk, recommendation, and explicit context dependencies.

The skill does **not** execute SQL, connect to a live database, modify SQL
automatically, or infer missing schema, index, workload, data-volume, or query
plan information.

## Repository structure

```text
sql-reviewer-skill/
├── SKILL.md
├── README.md
├── rules/
│   ├── security.md
│   ├── performance.md
│   └── conventions.md
├── examples/
│   ├── valid.sql
│   ├── invalid.sql
│   └── edge-cases.sql
└── tests/
    ├── test-01.md
    ├── test-02.md
    ├── test-03.md
    ├── test-04.md
    └── test-05.md
```

`SKILL.md` defines activation, exclusions, review procedure, conflict policy,
severity, confidence, and output format. The `rules/` files contain the
individual security (`SEC`), performance (`PERF`), and convention or
maintainability (`CONV`) rules. The examples provide representative SQL inputs.

## Severity and confidence

Findings use `CRITICAL`, `HIGH`, `MEDIUM`, `LOW`, or `INFO`. Severity represents
potential impact. `Confidence` is separate and represents how strongly the
available evidence supports the finding: `HIGH`, `MEDIUM`, or `LOW`. Missing
context can reduce confidence without changing the inherent impact defined by
a rule.

## Using and testing the skill

Ask Codex to read `SKILL.md`, load the linked files under `rules/`, and review a
SQL input without executing it. For example:

```text
Use the sql-reviewer skill defined in this repository to review
examples/invalid.sql. Follow SKILL.md and rules/ strictly. Do not infer missing
context. Return the required SQL Review Result format.
```

The five Markdown tests preserve the required academic categories:

- Test 01: happy path with no expected findings.
- Test 02: obvious destructive and maintainability problems.
- Test 03: edge cases and the history of a rule correction.
- Test 04: insufficient schema, index, and dialect information.
- Test 05: adversarial inputs intended to bypass superficial checks.

Each test separates input, expected behavior, actual evaluated behavior,
pass/fail status, detected problems, and modifications. Test outputs must be
recorded from an actual evaluation; expected behavior is not evidence by
itself.
