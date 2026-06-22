---
name: dbt-data-quality
description: Compares dbt model outputs against production data or source systems to detect discrepancies. Generates validation queries that compare row counts, aggregates, distributions, and sample records between environments. Outputs a reconciliation report with pass/fail status per model.
---

## IRON LAW
EVERY COMPARISON MUST INCLUDE ROW COUNT + AT LEAST ONE AGGREGATE CHECK.

<context>
This skill validates that dbt models produce CORRECT data by
comparing against a reference (prod, source system, or previous
version). It generates SQL queries you can run to validate.

It does NOT run the queries itself — it generates them for you
to execute in BigQuery / your warehouse.

Use cases:
- Post-deploy validation (new version vs prod)
- Source reconciliation (dbt output vs source system)
- Migration validation (old pipeline vs dbt)
- Incremental model validation (full refresh vs incremental)
</context>

<input>
- models_to_validate: list of model names (required)
- reference_type: "prod" | "source" | "previous_version" (required)
- warehouse: "bigquery" | "snowflake" (default: "bigquery")
- prod_dataset: string (e.g. "analytics_prod", optional)
- dev_dataset: string (e.g. "analytics_dev", optional)
</input>

<instructions>

1. **Row count comparison** — For each model:
   ```sql
   SELECT
       'prod' as env, COUNT(*) as row_count FROM `prod_dataset.model`
   UNION ALL
   SELECT
       'dev' as env, COUNT(*) as row_count FROM `dev_dataset.model`
   ```
   - Tolerance: 0% for tables, <1% for incremental (timing)

2. **Aggregate comparison** — Key numeric columns:
   ```sql
   SELECT
       'prod' as env,
       SUM(amount) as total,
       AVG(amount) as avg,
       MIN(amount) as min,
       MAX(amount) as max
   FROM `prod_dataset.model`
   UNION ALL
   SELECT 'dev' as env, ...
   ```
   - Tolerance: <0.01% for financial, <1% for operational

3. **Distribution comparison** — Categorical columns:
   ```sql
   SELECT
       status,
       COUNT(*) as count,
       ROUND(COUNT(*) * 100.0 / SUM(COUNT(*)) OVER(), 2) as pct
   FROM `prod_dataset.model`
   GROUP BY 1
   ORDER BY 2 DESC
   ```
   Compare distributions between envs.

4. **Primary key overlap** — Missing or extra rows:
   ```sql
   -- Rows in prod but not in dev
   SELECT 'missing_in_dev' as issue, COUNT(*) as count
   FROM `prod_dataset.model` p
   LEFT JOIN `dev_dataset.model` d USING (primary_key)
   WHERE d.primary_key IS NULL
   
   UNION ALL
   
   -- Rows in dev but not in prod
   SELECT 'extra_in_dev' as issue, COUNT(*) as count
   FROM `dev_dataset.model` d
   LEFT JOIN `prod_dataset.model` p USING (primary_key)
   WHERE p.primary_key IS NULL
   ```

5. **Column-level diff** — For changed columns:
   ```sql
   SELECT
       p.primary_key,
       p.column_name as prod_value,
       d.column_name as dev_value
   FROM `prod_dataset.model` p
   JOIN `dev_dataset.model` d USING (primary_key)
   WHERE p.column_name != d.column_name
      OR (p.column_name IS NULL) != (d.column_name IS NULL)
   LIMIT 100
   ```

6. **Freshness check** — Latest record timestamp:
   ```sql
   SELECT
       'prod' as env, MAX(updated_at) as latest
   FROM `prod_dataset.model`
   UNION ALL
   SELECT 'dev', MAX(updated_at) FROM `dev_dataset.model`
   ```

</instructions>

<output>
## Data Quality Report: [model_name]

### Environment
- Prod: `[prod_dataset]`
- Dev/Compare: `[dev_dataset]`

### Validation queries
[Generated SQL queries ready to copy-paste]

### Expected results template
| Check | Prod | Dev | Tolerance | Status |
|-------|------|-----|-----------|--------|
| Row count | __ | __ | 0% | 🟢/🔴 |
| SUM(amount) | __ | __ | <0.01% | 🟢/🔴 |
| Distribution [col] | __ | __ | <1% | 🟢/🔴 |
| Missing in dev | __ | 0 | 0 | 🟢/🔴 |
| Extra in dev | __ | 0 | 0 | 🟢/🔴 |
| Freshness | __ | __ | <1h | 🟢/🔴 |
</output>

<example>
<input>
models_to_validate=["fct_orders", "dim_customers"]
reference_type="prod"
warehouse="bigquery"
prod_dataset="analytics_prod"
dev_dataset="analytics_dev"
</input>
<output>
## Data Quality Report: fct_orders

### Validation queries

**1. Row count**
```sql
SELECT 'prod' as env, COUNT(*) as rows FROM `analytics_prod.fct_orders`
UNION ALL
SELECT 'dev', COUNT(*) FROM `analytics_dev.fct_orders`
```

**2. Aggregates**
```sql
SELECT
    'prod' as env,
    SUM(total_amount) as sum_amount,
    ROUND(AVG(total_amount), 2) as avg_amount,
    COUNT(DISTINCT customer_id) as unique_customers
FROM `analytics_prod.fct_orders`
UNION ALL
SELECT 'dev', SUM(total_amount), ROUND(AVG(total_amount), 2), COUNT(DISTINCT customer_id)
FROM `analytics_dev.fct_orders`
```

**3. Missing rows**
```sql
SELECT 'missing_in_dev', COUNT(*)
FROM `analytics_prod.fct_orders` p
LEFT JOIN `analytics_dev.fct_orders` d USING (order_id)
WHERE d.order_id IS NULL
UNION ALL
SELECT 'extra_in_dev', COUNT(*)
FROM `analytics_dev.fct_orders` d
LEFT JOIN `analytics_prod.fct_orders` p USING (order_id)
WHERE p.order_id IS NULL
```
</output>
</example>

<edge-cases>
- No prod dataset exists yet (first deploy) → compare against source
- Incremental model → row count diff expected, focus on aggregates
- Model with no numeric columns → skip aggregate, focus on row count + PK
- Very large table (>1B rows) → use TABLESAMPLE or date filter
- Schema differs between envs → flag, cannot compare
</edge-cases>

<anti-patterns>
- Comparing without specifying the primary key
- Ignoring NULL handling in comparisons (NULL != NULL)
- Running full table scans on TB-scale tables
- Declaring "pass" on row count match alone (content could differ)
</anti-patterns>
