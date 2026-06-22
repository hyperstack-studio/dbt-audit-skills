# BigQuery Optimization — Règles spécifiques

## Partitioning (/7)

### Quand partitionner
- Tables > 1 GB ou > 1M rows
- Colonne DATE ou TIMESTAMP utilisée dans les WHERE fréquents
- Tables de faits (fct_*) : quasi toujours

### Config dbt
```sql
{{ config(
    materialized='table',
    partition_by={
        "field": "created_at",
        "data_type": "timestamp",
        "granularity": "day"
    }
) }}
```

### Checks
| Check | Pass | Fail |
|-------|------|------|
| Tables >1GB partitionnées | Oui | Non = full scan à chaque query |
| Granularité adaptée | day pour daily, month pour historique | hour quand inutile (surcoût metadata) |
| `require_partition_filter = true` | Configuré sur tables >10GB | Absent = queries accidentelles coûteuses |

## Clustering (/7)

### Quand clusterer
- Colonnes dans WHERE, GROUP BY, ORDER BY fréquents
- Max 4 colonnes de clustering (ordre = important)
- Ordre : de la plus filtrée à la moins filtrée

### Config dbt
```sql
{{ config(
    materialized='table',
    partition_by={"field": "order_date", "data_type": "date"},
    cluster_by=["customer_id", "product_category", "region"]
) }}
```

### Checks
| Check | Pass | Fail |
|-------|------|------|
| Tables >1GB clusterées | Sur les colonnes de filtre fréquents | Pas de clustering |
| Ordre des clusters | Plus filtré → moins filtré | Ordre arbitraire |
| Pas de sur-clustering | <=4 colonnes pertinentes | Clustering sur des colonnes jamais filtrées |

## SELECT * (/3)

### Règle
- JAMAIS de `SELECT *` dans les modèles finaux (marts)
- Acceptable en staging si la source est petite et stable
- Toujours sélectionner explicitement les colonnes nécessaires

### Impact coût
- BigQuery facture par volume de données lues
- `SELECT *` sur une table de 50 colonnes quand on en utilise 5 = 10x le coût

## Autres optimizations (/3)

### UNNEST pour les repeated fields
```sql
-- 🔴 Coûteux
SELECT * FROM events, events.params

-- 🟢 Optimisé
SELECT event_name, param.key, param.value
FROM events, UNNEST(params) AS param
WHERE param.key = 'page_title'
```

### Approximate aggregations
```sql
-- 🟡 Exact mais lent sur gros volumes
SELECT COUNT(DISTINCT user_id) FROM events

-- 🟢 ~2% d'erreur mais 10x plus rapide
SELECT APPROX_COUNT_DISTINCT(user_id) FROM events
```

### Eviter les JOINs inutiles
- Si on ne garde qu'une colonne de la table jointe → sous-requête
- Si la table jointe est petite → la pré-filtrer en CTE

## Estimation de coûts

| Opération | Coût BigQuery (on-demand) |
|-----------|---------------------------|
| 1 TB lu | ~$6.25 |
| Full scan table 100GB daily | ~$18.75/jour = ~$562/mois |
| Même table avec partition + filtre | ~$0.60/jour = ~$18/mois |
| SELECT * vs SELECT 5 cols (50 cols total) | 10x le coût |

### Formule rapide
```
Coût mensuel estimé = (taille_table_GB × nb_queries_jour × 30 × $6.25) / 1000
```
