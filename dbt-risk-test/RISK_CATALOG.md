# Risk Catalog — Tous les risques dbt par catégorie

## 🔴 CRITICAL — Corruption de données

| Risk ID | Description | Impact | Probabilité |
|---------|-------------|--------|-------------|
| R-PK-01 | PK non unique | Duplication de lignes dans les marts | Haute si JOINs 1:N |
| R-PK-02 | PK nullable | Lignes orphelines impossibles à tracer | Moyenne |
| R-FK-01 | FK orpheline (ref sans relationships test) | Jointures qui perdent des lignes silencieusement | Haute |
| R-MATH-01 | SUM de ratios / AVG de AVG | Métriques business fausses | Haute si dashboard |
| R-MATH-02 | Division par zéro sans SAFE_DIVIDE | Query qui crash en prod | Moyenne |
| R-JOIN-01 | JOIN 1:N qui duplique des lignes | Montants doublés/triplés dans les agrégations | Haute |
| R-INCR-01 | Incremental sans on_schema_change | Nouvelles colonnes source ignorées silencieusement | Moyenne |

## 🟡 HIGH — Données incorrectes non détectées

| Risk ID | Description | Impact | Probabilité |
|---------|-------------|--------|-------------|
| R-ENUM-01 | Colonne status/type sans accepted_values | Nouvelle valeur non traitée par le CASE WHEN | Haute |
| R-FRESH-01 | Source sans freshness check | Dashboard avec données de J-3 sans alerte | Moyenne |
| R-RANGE-01 | Montant négatif non filtré | Revenue négative dans le reporting | Basse |
| R-NULL-01 | COALESCE qui masque des NULLs business-critiques | Faux 0 au lieu de "donnée manquante" | Moyenne |
| R-FILTER-01 | WHERE qui drop des lignes silencieusement | Écart entre source et mart inexpliqué | Haute |
| R-SCHEMA-01 | Colonne source renommée/supprimée | Modèle qui crash ou renvoie NULL | Moyenne |
| R-DUP-01 | Pas de dedup sur source avec duplicates | Comptages gonflés | Haute |

## 🔵 MEDIUM — Qualité dégradée

| Risk ID | Description | Impact | Probabilité |
|---------|-------------|--------|-------------|
| R-DOC-01 | Modèle sans description | Équipe ne sait pas ce que le modèle fait | Basse |
| R-DOC-02 | Colonne calculée sans doc | Métrique mal interprétée par les analystes | Moyenne |
| R-PERF-01 | Full scan sur grande table sans partition | Coûts BigQuery élevés | Haute |
| R-PERF-02 | SELECT * en production | Données lues inutilement | Moyenne |
| R-STYLE-01 | Nommage incohérent (mix camelCase/snake_case) | Confusion, erreurs de ref() | Basse |

## Mapping risque → test dbt

| Risk ID | Test natif | dbt-expectations | elementary |
|---------|-----------|-----------------|------------|
| R-PK-01 | `unique` | | |
| R-PK-02 | `not_null` | | |
| R-FK-01 | `relationships` | | |
| R-MATH-01 | Unit test | | |
| R-MATH-02 | | `expect_column_values_to_be_between` | |
| R-JOIN-01 | `unique` post-join | | |
| R-ENUM-01 | `accepted_values` | `expect_column_values_to_be_in_set` | |
| R-FRESH-01 | `freshness` (source) | | `freshness_anomalies` |
| R-RANGE-01 | | `expect_column_values_to_be_between` | `column_anomalies` |
| R-NULL-01 | `not_null` (conditionnel) | `expect_column_values_to_not_be_null` | |
| R-SCHEMA-01 | | | `schema_changes` |
| R-DUP-01 | `unique` | `expect_compound_columns_to_be_unique` | `volume_anomalies` |
