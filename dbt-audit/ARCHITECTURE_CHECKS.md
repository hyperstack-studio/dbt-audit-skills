# Architecture Checks — Critères détaillés

## DAG Health (/25)

| Critère | Points | Pass | Fail |
|---------|--------|------|------|
| Pas de source directe dans marts | /5 | Toute source passe par stg_ | Source → mart directement |
| Pas d'orphelin | /5 | Tous les modèles ont >=1 downstream | Modèle sans consommateur |
| Fan-out raisonnable | /5 | Max 8 downstream par modèle | >10 downstream = revue archi |
| Profondeur DAG | /5 | <=4 hops source-to-mart | >4 hops = trop de couches |
| Pas de dépendance circulaire | /5 | DAG acyclique | Cycle détecté |

### Conventions de nommage attendues
```
sources/          → raw data (non transformé)
staging/          → stg_[source]__[entity].sql (1:1 avec source, renommage + cast)
intermediate/     → int_[entity]_[verbe].sql (logique métier intermédiaire)
marts/            → fct_[entity].sql / dim_[entity].sql (tables finales)
```

### Red flags DAG
- Source → mart sans staging = couplage direct, impossible à refactorer
- Modèle staging avec logique métier = violation de layer
- Mart qui ref() un autre mart = potentiel cycle ou sur-couche
- Plus de 3 int_ entre staging et mart = sur-engineering

## Materialization (/20)

| Critère | Points | Pass | Fail |
|---------|--------|------|------|
| Staging en view ou ephemeral | /5 | Pas de table pour du simple rename/cast | Staging en table = coût inutile |
| Gros volumes en incremental | /5 | >10M rows = incremental | >10M en table full refresh |
| Marts en table | /5 | Modèles BI-facing en table | Mart en view = performance |
| Ephemeral pour CTEs partagées | /5 | CTEs réutilisées = ephemeral | Dupliquer la CTE dans N modèles |

### Matrice de décision
| Volume | Fréquence update | Materialization |
|--------|-------------------|-----------------|
| <1M rows | Quotidien | view |
| 1-10M rows | Quotidien | table |
| >10M rows | Quotidien | incremental |
| Toute taille | Temps réel | incremental (merge) |
| N/A | Jamais queryé directement | ephemeral |

## Join Logic (/20)

| Critère | Points | Pass | Fail |
|---------|--------|------|------|
| Pas de cartesian join | /5 | Toujours une clause ON explicite | CROSS JOIN ou ON 1=1 |
| Joins sur colonnes clusterées | /5 | JOIN sur PK/FK ou colonnes indexées | JOIN sur colonnes non-clusterées |
| Max 5 joins par modèle | /5 | <=5 | >5 = splitter en int_ |
| Types de join appropriés | /5 | INNER quand possible | LEFT JOIN systématique sans raison |

### Patterns à détecter
```sql
-- 🔴 Cartesian join
SELECT * FROM a, b

-- 🔴 Always-true join
SELECT * FROM a JOIN b ON 1=1

-- 🟡 Self-join remplaçable par window function
SELECT a.*, b.prev_value
FROM orders a
JOIN orders b ON a.user_id = b.user_id AND b.order_date < a.order_date

-- 🟢 Mieux :
SELECT *, LAG(value) OVER (PARTITION BY user_id ORDER BY order_date) as prev_value
FROM orders
```

## Job Scheduling (/15)

| Critère | Points | Pass | Fail |
|---------|--------|------|------|
| Fréquence adaptée au besoin | /5 | Daily pour du reporting, hourly pour du temps réel | Hourly pour du reporting mensuel |
| Freshness tests sur sources | /5 | `loaded_at_field` + `warn_after` + `error_after` | Sources sans freshness check |
| on_schema_change configuré | /5 | `sync_all_columns` ou `append_new_columns` | Pas de gestion des schema changes |
