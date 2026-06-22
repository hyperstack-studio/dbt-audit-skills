# Test Patterns — Templates yaml et SQL

## Tests natifs dbt

### Primary key (obligatoire sur TOUT modèle)
```yaml
columns:
  - name: order_id
    tests:
      - unique
      - not_null
```

### Foreign key
```yaml
columns:
  - name: customer_id
    tests:
      - not_null
      - relationships:
          to: ref('dim_customers')
          field: customer_id
```

### Accepted values (enum/status)
```yaml
columns:
  - name: order_status
    tests:
      - accepted_values:
          values: ['pending', 'confirmed', 'shipped', 'delivered', 'cancelled']
```

## dbt-expectations

### Range validation
```yaml
columns:
  - name: total_amount
    tests:
      - dbt_expectations.expect_column_values_to_be_between:
          min_value: 0
          max_value: 1000000
          row_condition: "is_refunded = false"
```

### Regex pattern
```yaml
columns:
  - name: email
    tests:
      - dbt_expectations.expect_column_values_to_match_regex:
          regex: "^[a-zA-Z0-9_.+-]+@[a-zA-Z0-9-]+\\.[a-zA-Z0-9-.]+$"
```

### Row count stability
```yaml
models:
  - name: fct_orders
    tests:
      - dbt_expectations.expect_table_row_count_to_be_between:
          min_value: 1000
          max_value: 10000000
```

### Composite unique
```yaml
models:
  - name: fct_daily_revenue
    tests:
      - dbt_expectations.expect_compound_columns_to_be_unique:
          column_list: ["date_day", "region", "product_id"]
```

## elementary

### Freshness anomaly
```yaml
models:
  - name: fct_orders
    tests:
      - elementary.freshness_anomalies:
          timestamp_column: updated_at
          where: "order_status != 'draft'"
```

### Volume anomaly
```yaml
models:
  - name: fct_orders
    tests:
      - elementary.volume_anomalies:
          timestamp_column: created_at
```

### Schema changes
```yaml
models:
  - name: stg_stripe__payments
    tests:
      - elementary.schema_changes
```

## Source freshness
```yaml
sources:
  - name: stripe
    database: raw_stripe
    loaded_at_field: _fivetran_synced
    freshness:
      warn_after: {count: 12, period: hour}
      error_after: {count: 24, period: hour}
    tables:
      - name: payments
      - name: customers
```

## Unit tests (dbt >= 1.8)

### Test de formule
```yaml
unit_tests:
  - name: test_conversion_rate_calculation
    model: fct_metrics
    given:
      - input: ref('int_daily_events')
        rows:
          - {date_day: '2024-01-01', visits: 100, conversions: 5}
          - {date_day: '2024-01-02', visits: 200, conversions: 20}
    expect:
      rows:
        - {date_day: '2024-01-01', conversion_rate: 0.05}
        - {date_day: '2024-01-02', conversion_rate: 0.10}
```

### Test de dedup
```yaml
unit_tests:
  - name: test_dedup_keeps_latest
    model: stg_salesforce__contacts
    given:
      - input: source('salesforce', 'contacts')
        rows:
          - {id: 1, name: 'Alice', updated_at: '2024-01-01'}
          - {id: 1, name: 'Alice B', updated_at: '2024-06-01'}
    expect:
      rows:
        - {id: 1, name: 'Alice B'}
```

## dbt-audit-helper (post-refactoring)

### Comparer deux modèles
```sql
{{ audit_helper.compare_relations(
    a_relation=ref('fct_orders_v1'),
    b_relation=ref('fct_orders_v2'),
    primary_key='order_id'
) }}
```

### Comparer colonnes spécifiques
```sql
{{ audit_helper.compare_column_values(
    a_relation=ref('fct_orders_v1'),
    b_relation=ref('fct_orders_v2'),
    primary_key='order_id',
    column_to_compare='total_amount'
) }}
```
