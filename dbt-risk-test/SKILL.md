---
name: dbt-risk-test
description: Scans a dbt project to identify all data risks (missing tests, untested joins, schema drift, freshness gaps) and maps them to existing or missing tests. Outputs a risk matrix with severity, probability, and recommended tests to add. Consult RISK_CATALOG.md for risk definitions and TEST_PATTERNS.md for test templates.
---

## IRON LAW
EVERY RISK MUST HAVE A RECOMMENDED TEST. NO EXCEPTION.
RANK RISKS BY "WHAT BREAKS IF THIS HAPPENS" — NOT BY CATEGORY.

<context>
This skill identifies RISKS and maps them to TESTS.
It does NOT fix code (use dbt-optimize) or audit architecture
(use dbt-audit).

Connected systems:
- **dbt**: reads schema.yml, SQL models, manifest.json
- **GitHub**: generates PRs to add missing tests in schema.yml

PRIORITIZATION: a missing `unique` test on the PK of fct_revenue
(feeds 3 C-level dashboards) is 🔴 CRITICAL. A missing `not_null`
on a staging column used in 0 downstream models is 🔵 LOW.
For each risk, answer: "if this risk materializes, who sees wrong
data and what decision do they make with it?"

Key packages:
- dbt native (unique, not_null, accepted_values, relationships)
- dbt-expectations (regex, distributions, freshness, ranges)
- elementary (anomaly detection, schema changes, volume monitoring)
- dbt-audit-helper (data comparison after refactoring)
</context>

<input>
- project_path: string (path to dbt project root, required)
- focus: "all" | "critical-only" (default: "all")
- create_prs: boolean (default: false — adds test yaml in PRs)
</input>

<instructions>

1. **Inventory existing tests** — Parse all schema.yml:
   - Count tests per model
   - Count tests per type (unique, not_null, relationships, custom)
   - Identify models with ZERO tests
   - Calculate test coverage %

2. **Primary key risks** — For each model:
   - PK identified? (column ending in _id or composite)
   - `unique` test on PK? → if missing = 🔴 CRITICAL
   - `not_null` test on PK? → if missing = 🔴 CRITICAL

3. **Foreign key risks** — For each ref():
   - `relationships` test exists? → if missing = 🟡 HIGH
   - Orphan rows possible? (LEFT JOIN without test)

4. **Data integrity risks**:
   - Enum/status columns without `accepted_values`
   - Numeric columns without range validation
   - Date columns without freshness check
   - Boolean columns with NULL values
   - Amount columns that could be negative

5. **Schema drift risks**:
   - Source columns not in schema.yml
   - No `on_schema_change` config on incremental models
   - No elementary `schema_changes` monitor

6. **Freshness risks**:
   - Sources without `loaded_at_field`
   - No `warn_after` / `error_after` configured
   - Stale data risk on critical models

7. **Business logic risks**:
   - Aggregations that could produce wrong results (sum of ratios)
   - JOINs that could duplicate rows (1:N without dedup)
   - Filters that could silently drop rows
   - COALESCE that hides NULLs that should surface

</instructions>

<output>
## Risk/Test Matrix: [project_name]

### Coverage Summary
| Metric | Value |
|--------|-------|
| Total models | __ |
| Models with tests | __ (__%) |
| Models with 0 tests | __ |
| Total tests | __ |
| Tests per model (avg) | __ |

### Risk Matrix
| # | Risk | Model | Severity | Test exists? | Recommended test |
|---|------|-------|----------|-------------|------------------|
| 1 | PK not unique | fct_orders | 🔴 CRITICAL | ❌ | `unique` on order_id |
| 2 | FK orphans | dim_customers | 🟡 HIGH | ❌ | `relationships` customer_id → stg |
| 3 | Stale source | src_stripe | 🟡 HIGH | ❌ | `freshness: warn_after: {count: 24, period: hour}` |
| ... | | | | | |

### Priority actions
1. 🔴 Add [N] critical tests (PK unique + not_null) — blocks data corruption
2. 🟡 Add [N] high-priority tests (FK, freshness) — prevents silent failures
3. 🔵 Add [N] nice-to-have tests (ranges, enums) — improves data quality

### Recommended packages to install
- [ ] dbt-expectations (if not installed)
- [ ] elementary (if not installed)
</output>

<example>
<input>
project_path="~/dev/analytics-dbt", focus="all"
</input>
<output>
## Risk/Test Matrix: analytics

### Coverage Summary
| Metric | Value |
|--------|-------|
| Total models | 42 |
| Models with tests | 18 (43%) |
| Models with 0 tests | 24 |
| Total tests | 67 |
| Tests per model (avg) | 1.6 |

### Risk Matrix (top 5)
| # | Risk | Model | Severity | Test? | Recommended |
|---|------|-------|----------|-------|-------------|
| 1 | PK not tested | fct_revenue | 🔴 | ❌ | `unique` + `not_null` on revenue_id |
| 2 | SUM of ratios | fct_revenue:45 | 🔴 | ❌ | Unit test: expected output vs actual |
| 3 | Source freshness | stg_salesforce__deals | 🟡 | ❌ | `freshness: warn_after: 12h, error_after: 24h` |
| 4 | No accepted_values | dim_customers.status | 🟡 | ❌ | `accepted_values: ['active','churned','trial']` |
| 5 | JOIN may duplicate | int_orders_enriched | 🟡 | ❌ | `unique` on order_id after join |
</output>
</example>

<edge-cases>
- Project with 0 tests → flag everything, prioritize PK tests first
- 200+ models → focus="critical-only" to surface top 20 risks
- No manifest.json → parse SQL files directly for ref() dependencies
- Custom tests (macros) → inventory them but can't validate logic
- Elementary already installed → incorporate its anomaly tests in coverage
</edge-cases>

<anti-patterns>
- Listing risks without recommending specific tests
- Recommending tests that already exist
- Flagging non-critical columns as 🔴 (e.g. description field null)
- Ignoring business logic risks (sum of ratios, join duplicates)
</anti-patterns>
