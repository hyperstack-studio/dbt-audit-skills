# Méthodologie de scoring

Chaque skill produit un score `/100`. Cette page explique d'où viennent les poids,
ce que le score mesure, et — surtout — ce qu'il **ne** mesure pas.

## Ce que le score est (et n'est pas)

Le score est un **instrument directionnel et comparatif**, pas une note absolue.

- ✅ Utile pour : suivre un projet dans le temps, comparer deux projets, prioriser
  les chantiers, objectiver une conversation avec une équipe data.
- ❌ Pas conçu pour : certifier une qualité dans l'absolu, se substituer au jugement
  d'un humain, ou être comparé entre warehouses différents sans contexte.

Les poids sont des **heuristiques calibrées sur l'expérience d'audit terrain
d'Hyperstack**, pas une formule dérivée mathématiquement. On les assume comme tels.
Un projet à 67/100 n'est pas « objectivement 67 % bon » — il a des faiblesses
concrètes, listées et priorisées dans le rapport. **Le score sert à ouvrir la
discussion ; les findings sont la vraie valeur.**

## Le principe directeur

Deux choses comptent vraiment dans un projet dbt de production :

1. **Les chiffres faux** — toute dimension qui peut produire un nombre incorrect
   dans un dashboard que quelqu'un regarde pour décider.
2. **L'argent gaspillé** — coûts de calcul (BigQuery) évitables.

Une troisième dimension, plus indirecte mais réelle, pèse aussi : la
**fondation structurelle** (DAG, conventions) — parce qu'elle détermine à quel
point tout le reste est fiable et réparable.

Les poids reflètent ce mélange, skill par skill.

## dbt-audit — Architecture `/100`

| Dimension | Poids | Pourquoi ce poids |
|-----------|-------|-------------------|
| DAG Health | 25 | Fondation. Un DAG cassé (sources branchées en direct sur les marts, cycles, 6 couches) rend tout le reste plus difficile à corriger et propage les erreurs largement. Dette structurelle. |
| Materialization | 20 | Levier double : coût (full refresh inutile) + fraîcheur/perf. |
| Join Logic | 20 | Driver direct de chiffres faux (duplication de lignes) **et** de coût. |
| BigQuery Optimization | 20 | Levier de coût le plus direct (partition, clustering, SELECT *). |
| Job Scheduling | 15 | Opérationnel. Produit rarement des chiffres faux, impacte surtout fraîcheur et coût à la marge. |

## dbt-optimize — Code `/100`

> ⚠️ Poids rééquilibrés vs la v1. La v1 mettait Readability (impact data nul)
> à égalité avec Formula Coherence (impact data majeur), ce qui contredisait
> l'IRON LAW du skill (« rank by downstream impact, not style severity »).
> Corrigé ci-dessous.

| Dimension | Poids | Pourquoi ce poids |
|-----------|-------|-------------------|
| Formula Coherence | 30 | Le seul driver direct de chiffres faux dans ce skill (sum of ratios, avg of avg, division par zéro). Poids le plus élevé, cohérent avec l'IRON LAW. |
| Documentation | 20 | Une colonne calculée non documentée → l'analyste l'interprète mal → décision faussée. Impact downstream réel. |
| Readability | 20 | Maintenabilité. Important dans un skill de qualité de code, mais aucun impact direct sur les chiffres. |
| CTE Quality | 15 | Maintenabilité / lisibilité structurelle. |
| Macro Opportunities | 15 | DRY / dette de duplication. Impact data nul. |

## dbt-risk-test — Tests `/100`

Ce skill ne produit pas un score `/100` pondéré mais une **matrice de risques** +
un **taux de couverture de tests**. La priorisation se fait par sévérité
(🔴 CRITICAL / 🟡 HIGH / 🔵 MEDIUM), définie dans [RISK_CATALOG.md](dbt-risk-test/RISK_CATALOG.md).
La sévérité répond à une seule question : *« si ce risque se matérialise, qui voit
des données fausses et quelle décision prend-il avec ? »*

## dbt-data-quality — Validation `/100`

Pas de score pondéré non plus : un statut **pass/fail par check**
(row count, agrégats, distribution, PK overlap, fraîcheur) avec des tolérances
explicites (0 % pour les tables, < 0,01 % pour le financier, etc.). Le skill
**génère** les queries de comparaison ; il ne les exécute pas.

## dbt-pm — Validation métier

Pas de score : un **plan d'action validé** (confirmed / dismissed / needs-discussion).
Sa fonction est précisément de challenger les scores et findings des autres skills
avant qu'ils ne deviennent des PR. Un score ne devient une action que s'il survit
au filtre métier.

## Note sur les chiffres en euros / dollars

⚠️ **Tous les montants ($/mois) dans les exemples de ce repo sont illustratifs.**
Ils montrent le *format* d'un finding, pas un résultat réel. Les vrais chiffres
sont calculés par le skill à partir de `INFORMATION_SCHEMA` (tailles de tables,
coût de scan) sur **ton** projet. Un finding sans chiffre issu de tes données
réelles n'est qu'une hypothèse — c'est l'IRON LAW de `dbt-audit`.
