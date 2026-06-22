# dbt Style Guide — Conventions

## Source : dbt Labs official + Brooklyn Data Co.

## SQL

### Keywords
- **Lowercase** : `select`, `from`, `where`, `join`, `group by`, `order by`
- Pas de : `SELECT`, `FROM`, `WHERE`

### Commas
- **Trailing commas** (en fin de ligne)
```sql
-- 🟢 Correct
select
    user_id,
    first_name,
    last_name,

-- 🔴 Incorrect
select
    user_id
    , first_name
    , last_name
```

### Indentation
- 4 espaces (pas de tabs)
- Sous-clauses indentées sous leur keyword parent
```sql
select
    user_id,
    first_name,
    count(*) as order_count
from {{ ref('stg_shopify__orders') }}
where
    status = 'completed'
    and created_at >= '2024-01-01'
group by 1, 2
```

### Ligne
- Max 120 caractères
- Un champ par ligne dans le SELECT
- Conditions WHERE sur des lignes séparées

## Nommage

### Colonnes
| Type | Convention | Exemple |
|------|-----------|---------|
| Primary key | `<object>_id` | `order_id` |
| Foreign key | `<referenced_object>_id` | `customer_id` |
| Boolean | `is_` ou `has_` | `is_active`, `has_subscription` |
| Timestamp | `<event>_at` | `created_at`, `updated_at` |
| Date | `<event>_date` | `order_date` |
| Montant | `<description>_amount` | `total_amount` |
| Count | `<description>_count` | `order_count` |

### Modèles
| Layer | Convention | Exemple |
|-------|-----------|---------|
| Staging | `stg_[source]__[entity]` | `stg_stripe__payments` |
| Intermediate | `int_[entity]_[verbe]` | `int_orders_pivoted` |
| Fact | `fct_[entity]` | `fct_orders` |
| Dimension | `dim_[entity]` | `dim_customers` |
| Metric | `mrt_[entity]_[grain]` | `mrt_revenue_daily` |

### Ordre des colonnes dans le SELECT
1. IDs (PK puis FK)
2. Strings (noms, labels, categories)
3. Numerics (amounts, counts, rates)
4. Booleans
5. Dates
6. Timestamps

## CTEs

### Structure
```sql
-- Import CTEs (one per source)
with

orders as (
    select * from {{ ref('stg_shopify__orders') }}
),

customers as (
    select * from {{ ref('stg_shopify__customers') }}
),

-- Logic CTEs
order_totals as (
    select
        customer_id,
        count(*) as order_count,
        sum(amount) as total_spent
    from orders
    group by 1
),

-- Final CTE
final as (
    select
        customers.customer_id,
        customers.first_name,
        order_totals.order_count,
        order_totals.total_spent
    from customers
    left join order_totals using (customer_id)
)

select * from final
```

### Règles
- Toujours terminer par `select * from final`
- Import CTEs = `select * from {{ ref() }}`
- Noms descriptifs (pas `cte1`, `t1`, `a`)
- Max 50 lignes par CTE (sinon → modèle intermédiaire)
- Pas de logique dans les import CTEs

## Formules — Erreurs fréquentes

### Sum of ratios
```sql
-- 🔴 FAUX : sommer des taux n'a pas de sens
SUM(conversion_rate) as total_conversion

-- 🟢 CORRECT : sommer numérateur et dénominateur
SUM(conversions) / NULLIF(SUM(visits), 0) as conversion_rate
```

### Average of averages
```sql
-- 🔴 FAUX : moyenne de moyennes ≠ moyenne globale
AVG(avg_order_value) as global_avg

-- 🟢 CORRECT : moyenne pondérée
SUM(total_revenue) / NULLIF(SUM(order_count), 0) as avg_order_value
```

### Division par zéro
```sql
-- 🔴 Crash si denominator = 0
numerator / denominator

-- 🟢 BigQuery
SAFE_DIVIDE(numerator, denominator)

-- 🟢 Standard SQL
numerator / NULLIF(denominator, 0)
```

### Arrondi prématuré
```sql
-- 🔴 FAUX : arrondir avant d'agréger perd en précision
SUM(ROUND(amount, 2)) as total

-- 🟢 CORRECT : arrondir après agrégation
ROUND(SUM(amount), 2) as total
```
