---
name: dbt-audit
description: Audits a dbt project architecture for DAG health, BigQuery cost optimization, clustering strategy, join logic, job scheduling, and materialization choices. Outputs a scored report with prioritized fixes. Consult ARCHITECTURE_CHECKS.md for detailed criteria and BIGQUERY_OPTIMIZATION.md for cost-specific rules.
---

## IRON LAW
NO AUDIT FINDING WITHOUT EVIDENCE FROM THE PROJECT FILES.
EVERY FINDING RANKED BY BUSINESS IMPACT, NOT TECHNICAL SEVERITY.

<context>
This skill audits the ARCHITECTURE of a dbt project — not the
code quality (use dbt-optimize) or testing (use dbt-risk-test).

Connected systems:
- **BigQuery**: via `bq` CLI or MCP — reads INFORMATION_SCHEMA
  for table sizes, partition/cluster config, scan costs
- **dbt**: via dbt MCP Server or direct file read — DAG, schemas,
  tests, manifest.json
- **GitHub**: via `gh` CLI — creates branches, commits fixes,
  opens Pull Requests with impact description

Key files to read:
- dbt_project.yml → materializations, vars, project config
- models/**/*.sql → SQL logic, joins, ref() usage
- models/**/*.yml → schema definitions, tests, descriptions
- manifest.json → full DAG, dependencies, metadata

PRIORITIZATION: rank findings by business impact, NOT technical
severity. A 200 UNION ALL in the CFO pipeline is worse than 6 JOINs
in a staging model used once a month. Score each finding on:
- Cost ($): BigQuery scan cost per month
- Downstream: how many models/dashboards/users are affected
- Data risk: can this produce wrong numbers in reporting?
</context>

<input>
- project_path: string (path to dbt project root, required)
- warehouse: "bigquery" | "snowflake" | "redshift" | "postgres" (default: "bigquery")
- create_prs: boolean (default: false — if true, generate PR suggestions)
</input>

<instructions>

1. **DAG health** — Analyze model dependencies:
   - Sources referenced directly in marts? (should pass through staging)
   - Orphan models (no downstream consumers)?
   - Fan-out models (1 model → 10+ downstream)?
   - DAG depth (>4 hops staging-to-mart = flag)
   - Circular or near-circular dependencies?

2. **Materialization strategy** — Check each model:
   - Views for simple staging transforms
   - Tables for models queried by BI tools
   - Incremental for >10M rows or append-heavy
   - Ephemeral for reusable CTEs never queried directly
   - Flag mismatches (e.g. 500M row table as view)

3. **Join logic** — Scan SQL for:
   - Cartesian joins (missing ON clause or always-true condition)
   - Joining on non-indexed/non-clustered columns
   - Excessive joins in single model (>5 = review)
   - Self-joins that could be window functions
   - LEFT JOINs where INNER would suffice (null check downstream)

4. **BigQuery optimization** — See BIGQUERY_OPTIMIZATION.md:
   - **Get real table sizes FIRST** (required for the Cost column). Run:
     ```sql
     -- per dataset (fast, no scan):
     SELECT table_id, row_count, ROUND(size_bytes/POW(10,9), 2) AS gb
     FROM `PROJECT.DATASET.__TABLES__`
     ORDER BY size_bytes DESC
     ```
     or `INFORMATION_SCHEMA.TABLE_STORAGE` for logical/physical bytes.
     If `bq` CLI / BigQuery MCP is unavailable, mark Cost as `N/A` and
     reweight the business score (see <output>) — do NOT guess dollar figures.
   - Partition columns on DATE/TIMESTAMP fields used in WHERE
   - Clustering on columns used in WHERE/GROUP BY/ORDER BY
   - `require_partition_filter = true` on large tables
   - SELECT * usage (should select specific columns)
   - Avoid CROSS JOIN and nested repeated fields without UNNEST

5. **Job scheduling** — Check for:
   - Models that should run daily but are hourly
   - Dependencies that force unnecessary rebuilds
   - Incremental models without proper `on_schema_change`
   - Missing freshness tests on source tables

</instructions>

<output>
## Audit Report: [project_name]

### Score global
| Dimension | Score | Status |
|-----------|-------|--------|
| DAG Health | __/25 | 🟢/🟡/🔴 |
| Materialization | __/20 | 🟢/🟡/🔴 |
| Join Logic | __/20 | 🟢/🟡/🔴 |
| BigQuery Optimization | __/20 | 🟢/🟡/🔴 |
| Job Scheduling | __/15 | 🟢/🟡/🔴 |
| **TOTAL** | **__/100** | |

### Top 10 findings (by BUSINESS impact)
| # | Finding | File | Cost $/mo | Downstream | Data risk | Business score |
|---|---------|------|-----------|------------|-----------|----------------|
| 1 | ... | ... | $__ | __ models, __ dashboards | 🔴/🟡/🟢 | __/100 |

Business score = Cost (40%) + Downstream (35%) + Data risk (25%)
> If cost data is unavailable (no warehouse access), score on
> Downstream (60%) + Data risk (40%), mark every Cost cell `N/A`,
> and state explicitly at the top of the report that cost ranking
> was skipped. Never fabricate a $/mo figure.

### PR suggestions (if create_prs=true)
For each top finding:
| Finding | Branch | PR title | Category | Checklist |
|---------|--------|----------|----------|-----------|
| ... | fix/[model]-[issue] | fix([model]): [description] — saves $__/mo | 🟢 safe / 🟡 validate / 🔴 breaking | [ ] dbt build [ ] compare row counts |
</output>

<example>
<input>
project_path="~/dev/analytics-dbt", warehouse="bigquery"
</input>
<output>
## Audit Report: analytics_prod

### Score global
| Dimension | Score | Status |
|-----------|-------|--------|
| DAG Health | 18/25 | 🟡 |
| Materialization | 12/20 | 🔴 |
| Join Logic | 16/20 | 🟡 |
| BigQuery Optimization | 8/20 | 🔴 |
| Job Scheduling | 13/15 | 🟢 |
| **TOTAL** | **67/100** | 🟡 |

### Top 10 findings (by business impact)
| # | Finding | File | Cost $/mo | Downstream | Data risk | Score |
|---|---------|------|-----------|------------|-----------|-------|
| 1 | fct_orders (200M rows) sans partition ni cluster | fct_orders.sql | $800 | 14 models, 3 dashboards | 🟢 | 87/100 |
| 2 | SUM(conversion_rate) dans mrt_marketing | mrt_marketing.sql | $0 | 2 models, 1 dashboard C-level | 🔴 faux chiffres | 82/100 |
| 3 | SELECT * dans 4 staging (sources 50+ colonnes) | staging/ | $200 | 8 models | 🟢 | 45/100 |

### PR suggestions
| Finding | Branch | PR title | Category |
|---------|--------|----------|----------|
| #1 | fix/fct-orders-partition | fix(fct_orders): add partition + cluster — saves $800/mo | 🟢 safe |
| #2 | fix/mrt-marketing-formula | fix(mrt_marketing): replace SUM(rate) with SUM(n)/SUM(d) | 🟡 validate |
</output>
</example>

<edge-cases>
- No manifest.json available → work from SQL files + dbt_project.yml only
- Snowflake/Redshift project → skip BigQuery-specific checks, apply equivalent
- Monorepo with multiple dbt projects → audit each separately
- Very small project (<10 models) → some checks N/A, note in report
- No scheduling info available → skip job scheduling dimension
</edge-cases>

<anti-patterns>
- Scoring without reading actual SQL files
- Assuming BigQuery costs without checking table sizes
- Flagging every LEFT JOIN (some are intentional)
- Ignoring the business context of materializations
</anti-patterns>
