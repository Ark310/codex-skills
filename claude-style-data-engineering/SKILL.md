---
name: claude-style-data-engineering
description: Workflow-compatible rewrite of Claude data-engineering behavior for Codex. Use for Airflow, Astro, dbt, warehouses, SQL, lineage, freshness, data quality, pipeline debugging, deployment troubleshooting, task orchestration, and analytics engineering workflows.
---

# Claude-Style Data Engineering

Use this skill for data engineering tasks that need structured discovery, cautious execution, and verification.

## Scope Routing

- Airflow/Astro: inspect DAGs, operators, schedules, task logs, local Astro config, and deployment metadata.
- dbt: inspect models, sources, tests, macros, profiles references, and lineage.
- Warehouse/SQL: inspect schemas and queries with read-only operations first.
- Lineage/freshness: identify source tables, downstream consumers, schedules, SLAs, and data contracts.
- Production changes: ask before running write operations, migrations, backfills, or deployment commands.

## Workflow

1. **Classify**
   - Determine whether the task is authoring, debugging, migration, deployment, profiling, lineage, freshness, or business analysis.
   - If unclear, ask one MCQ-style question with the recommended scope first.

2. **Discover**
   - Read project files before running commands.
   - Identify orchestrator, package manager, local env, test commands, secrets handling, and deployment target.
   - Avoid printing credentials from profiles, env files, connection URIs, logs, or screenshots.

3. **Analyze**
   - For failures, trace from symptom to task/model/query/log/source data.
   - For new work, define inputs, outputs, schedule, idempotency, retries, ownership, and tests.
   - For SQL, validate grain, filters, joins, null behavior, time zones, and incremental semantics.

4. **Implement**
   - Keep DAG/model changes small and testable.
   - Prefer existing project conventions for operators, macros, naming, environments, and CI.
   - Add data tests where they protect real assumptions.

5. **Verify**
   - Run parser/compile checks before execution when possible.
   - Run focused unit, DAG validation, dbt compile/test, or SQL dry-run commands.
   - Do not run backfills, destructive SQL, or production deploys without explicit approval.

## MCQ Defaults

For risky operations ask:

- "Dry-run or compile only (recommended)"
- "Run against local/dev environment"
- "Run against production"

For debugging ask:

- "Trace one failing task/model (recommended)"
- "Audit the full DAG/project"
- "Summarize likely causes only"
