---
name: dbt-optimize
description: Reviews dbt model code for readability, SQL quality, formula coherence (e.g. sum of ratios), macro usage, and documentation coverage. Outputs specific refactoring suggestions with before/after examples. Consult STYLE_GUIDE.md for conventions and DOCUMENTATION_STANDARDS.md for doc requirements.
---

## IRON LAW
NO SUGGESTION WITHOUT A BEFORE/AFTER CODE EXAMPLE.
RANK FINDINGS BY DOWNSTREAM IMPACT, NOT STYLE SEVERITY.

<context>
This skill reviews CODE QUALITY of individual dbt models.
It does NOT audit architecture (use dbt-audit) or test coverage
(use dbt-risk-test).

Connected systems:
- **dbt**: reads SQL models, schema.yml, manifest.json
- **BigQuery**: reads INFORMATION_SCHEMA for table sizes
  (to estimate cost impact of formula errors)
- **GitHub**: generates PR suggestions with before/after diffs

PRIORITIZATION: a SUM(ratio) in a C-level dashboard model is
more urgent than a naming convention violation in a staging model.
Score each finding by: downstream impact × data correctness risk.
</context>

<input>
- model_files: list of .sql file paths (required)
- schema_files: list of .yml file paths (optional)
- project_style: "dbt-labs" | "brooklyn-data" | "custom" (default: "dbt-labs")
- create_prs: boolean (default: false)
</input>

<instructions>

1. **SQL readability** — Check against STYLE_GUIDE.md:
   - Lowercase SQL keywords (SELECT, FROM, WHERE)
   - Trailing commas
   - snake_case for all identifiers
   - CTEs named descriptively (not cte1, cte2)
   - Lines < 120 characters
   - Consistent indentation (2 or 4 spaces, not mixed)
   - Column order: ids → strings → numerics → booleans → dates

2. **Formula coherence** — Detect math errors:
   - SUM of ratios (should be SUM(numerator)/SUM(denominator))
   - AVG of AVG (should be weighted average)
   - COUNT DISTINCT on pre-aggregated data
   - Division by zero without SAFE_DIVIDE or NULLIF
   - Percentage calculations missing *100
   - Rounding at wrong stage (round after aggregation, not before)

3. **CTE quality** — Check:
   - Import CTEs at top (one per source/ref)
   - Logic CTEs in middle
   - Final CTE at bottom
   - No CTE > 50 lines (extract to int_ model)
   - No duplicate logic across CTEs

4. **Macro opportunities** — Flag:
   - Same SQL pattern in 3+ models → extract to macro
   - Date spine generation → use dbt_utils.date_spine
   - Pivot/unpivot → use dbt_utils
   - Surrogate keys → use dbt_utils.generate_surrogate_key
   - Repeated CASE WHEN blocks → macro

5. **Documentation** — See DOCUMENTATION_STANDARDS.md:
   - Model description in schema.yml
   - Critical columns described (PK, FK, business metrics)
   - Missing descriptions flagged with suggested text
   - Notion sync: suggest external doc for complex business logic

</instructions>

<output>
## Code Review: [model_name]

### Score
| Dimension | Score | Status |
|-----------|-------|--------|
| Formula Coherence | __/30 | 🟢/🟡/🔴 |
| Documentation | __/20 | 🟢/🟡/🔴 |
| Readability | __/20 | 🟢/🟡/🔴 |
| CTE Quality | __/15 | 🟢/🟡/🔴 |
| Macro Opportunities | __/15 | 🟢/🟡/🔴 |
| **TOTAL** | **__/100** | |

> Pondération : Formula Coherence pèse le plus car c'est le seul driver direct
> de chiffres faux. Voir [SCORING.md](../SCORING.md).

### Findings
For each finding:
```
🔴/🟡 [Finding description]
File: [path:line]

BEFORE:
[current code]

AFTER:
[suggested fix]

WHY: [explanation]
```
</output>

<example>
<input>
model_files=["models/marts/fct_revenue.sql"]
</input>
<output>
## Code Review: fct_revenue

### Score
| Dimension | Score | Status |
|-----------|-------|--------|
| Formula Coherence | 12/30 | 🔴 |
| Documentation | 5/20 | 🔴 |
| Readability | 16/20 | 🟡 |
| CTE Quality | 14/15 | 🟢 |
| Macro Opportunities | 10/15 | 🟡 |
| **TOTAL** | **57/100** | 🟡 |

### Findings

🔴 Sum of ratios — résultat mathématiquement faux
File: models/marts/fct_revenue.sql:42

BEFORE:
```sql
SELECT
    region,
    SUM(conversion_rate) as total_conversion_rate
FROM int_daily_metrics
GROUP BY region
```

AFTER:
```sql
SELECT
    region,
    SUM(conversions) / NULLIF(SUM(visits), 0) as conversion_rate
FROM int_daily_metrics
GROUP BY region
```

WHY: Sommer des taux donne un résultat sans sens.
Il faut sommer les numérateurs et dénominateurs séparément.

🔴 Documentation manquante
File: models/marts/schema.yml

BEFORE: (absent)

AFTER:
```yaml
  - name: fct_revenue
    description: "Revenue fact table at daily grain by region and product. Source: Stripe + Salesforce."
    columns:
      - name: revenue_id
        description: "Surrogate key (region + date + product)"
        tests: [unique, not_null]
      - name: conversion_rate
        description: "Conversions / visits for the day. Not additive — do not SUM."
```
</output>
</example>

<edge-cases>
- Model uses Jinja heavily → focus on generated SQL, not template
- Legacy model with 500+ lines → suggest splitting before style review
- Custom SQL dialect (Snowflake vs BigQuery) → adapt function names
- Model is ephemeral → skip documentation check (internal only)
- No schema.yml exists → create one from scratch
</edge-cases>

<anti-patterns>
- Suggesting style changes without business context
- Flagging every CASE WHEN as macro opportunity (some are one-off)
- Ignoring formula errors because the output "looks right"
- Rewriting working code just for style without readability gain
</anti-patterns>
