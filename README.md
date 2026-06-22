# dbt Audit Skills

**5 skills [Claude Code](https://docs.claude.com/en/docs/claude-code/overview) qui auditent un projet dbt de bout en bout — architecture, code, tests, qualité des données — et qui challengent leurs propres findings contre les règles métier avant de proposer la moindre PR.**

Conçus et maintenus par [Hyperstack](https://hyperstack.studio) — agence data & IA, Paris.

> Un audit dbt manuel sérieux, c'est 2-3 jours d'un data engineer senior.
> Ces skills le font en quelques minutes, sur tes propres fichiers, avec des
> findings priorisés par **impact business** — pas par sévérité technique.

---

## Pourquoi ces skills existent

La plupart des outils d'audit dbt crachent une liste de problèmes techniques.
Le problème : **un `SUM(conversion_rate)` n'est pas forcément un bug.** Si l'équipe
calcule un score composite, c'est intentionnel. Une liste de findings « techniquement
vrais » mais aveugles au métier fait perdre la confiance d'une équipe data en une réunion.

Ces skills sont construits autour de deux principes :

1. **Pas de finding sans preuve issue de tes fichiers** (IRON LAW de chaque skill).
2. **Un finding n'est validé qu'après filtre métier** — c'est le rôle de `dbt-pm`,
   qui distingue le vrai bug du choix assumé avant toute Pull Request.

## Les 5 skills

| # | Skill | Ce qu'il audite | Sortie |
|---|-------|-----------------|--------|
| 1 | **dbt-audit** | Architecture : DAG, matérialisations, jointures, coûts BigQuery, scheduling | Score `/100` + top findings priorisés |
| 2 | **dbt-optimize** | Code : lisibilité SQL, cohérence des formules (sum of ratios…), macros, doc | Score `/100` + refactos avant/après |
| 3 | **dbt-risk-test** | Risques : tests manquants, joins non testés, schema drift, fraîcheur | Matrice de risques + test recommandé par risque |
| 4 | **dbt-data-quality** | Données : comparaison dev vs prod (row counts, agrégats, distributions) | Queries de validation prêtes à exécuter |
| 5 | **dbt-pm** | Challenge les findings des 4 autres contre les règles métier | Plan d'action validé (confirmed/dismissed/à discuter) |

### Workflow

```
dbt-audit → dbt-optimize → dbt-risk-test → dbt-data-quality
   (1)          (2)             (3)              (4)
                         ↓
                      dbt-pm (5)
               challenge les findings,
               valide avant toute PR
```

Chaque skill est autonome — tu peux n'utiliser que `dbt-audit`, ou enchaîner les cinq.

## Installation

Les skills Claude Code se placent dans un dossier `skills/`, soit global, soit par projet.

```bash
git clone https://github.com/hyperstack-studio/dbt-audit-skills.git

# Option A — global (disponible dans tous tes projets)
cp -r dbt-audit-skills/dbt-* ~/.claude/skills/

# Option B — par projet (versionné avec ton repo dbt)
cp -r dbt-audit-skills/dbt-* /chemin/vers/ton-projet/.claude/skills/
```

Vérifie l'installation en lançant `claude` puis en tapant `/` — les skills `dbt-*`
doivent apparaître. (Adapte l'URL du clone si tu utilises un fork.)

## Utilisation

### Audit complet d'architecture
```
Utilise le skill dbt-audit.

Projet : ~/dev/analytics-dbt
Warehouse : BigQuery

Audite l'architecture complète : DAG, matérialisations, jointures,
optimisation BigQuery, scheduling. Donne-moi le score /100 et les
10 findings les plus impactants.
```

### Review de code d'un modèle
```
Utilise le skill dbt-optimize.

Modèle : models/marts/fct_revenue.sql
Schema : models/marts/schema.yml

Vérifie la lisibilité, la cohérence des formules (attention aux sum of
ratios), les opportunités de macro, et la doc.
```

### Identifier tous les risques et tests manquants
```
Utilise le skill dbt-risk-test.

Projet : ~/dev/analytics-dbt
Focus : all

Liste tous les risques par sévérité. Pour chaque risque, donne le test
dbt recommandé (natif, expectations ou elementary). Calcule la couverture.
```

### Valider dev vs prod
```
Utilise le skill dbt-data-quality.

Modèles : fct_orders, dim_customers
Référence : prod
Prod dataset : analytics_prod
Dev dataset : analytics_dev

Génère les queries de validation à exécuter dans BigQuery.
```

### Challenger les findings avant PR
```
Utilise le skill dbt-pm.

Voici les findings de dbt-audit : [coller le rapport]
Contexte équipe : le marketing calcule un score d'engagement qui somme
volontairement des taux. Le pipeline financier est critique (CFO le
regarde chaque lundi).

Challenge chaque finding et produis un plan d'action validé.
```

## Structure du repo

```
.
├── README.md
├── SCORING.md                    ← méthodologie des scores (à lire)
├── LICENSE
│
├── dbt-audit/
│   ├── SKILL.md                  ← Architecture /100
│   ├── ARCHITECTURE_CHECKS.md    ← DAG, materialization, joins, scheduling
│   └── BIGQUERY_OPTIMIZATION.md  ← partition, clustering, coûts
│
├── dbt-optimize/
│   ├── SKILL.md                  ← Code quality /100
│   ├── STYLE_GUIDE.md            ← conventions SQL, CTEs, nommage, formules
│   └── DOCUMENTATION_STANDARDS.md ← schema.yml, descriptions
│
├── dbt-risk-test/
│   ├── SKILL.md                  ← matrice risque/test
│   ├── RISK_CATALOG.md           ← 20+ risques classés par sévérité
│   └── TEST_PATTERNS.md          ← templates yaml : natif, expectations, elementary
│
├── dbt-data-quality/
│   └── SKILL.md                  ← queries de validation dev vs prod
│
└── dbt-pm/
    └── SKILL.md                  ← challenge findings, plan d'action validé
```

## À savoir

- **Les scores `/100` sont des heuristiques directionnelles**, pas des notes
  absolues. La vraie valeur, ce sont les findings priorisés. Méthodologie complète
  et pondérations justifiées dans [SCORING.md](SCORING.md).
- **Tous les montants en $ dans les exemples sont illustratifs.** Les vrais
  chiffres sont calculés par le skill à partir de `INFORMATION_SCHEMA` sur ton projet.
- **Warehouse :** optimisé pour BigQuery. Snowflake/Redshift/Postgres partiellement
  supportés (les checks coûts BigQuery-spécifiques sont sautés).

## Écosystème

Ces skills complètent les suites existantes — aucune ne propose un audit complet
**scoré** + un filtre métier (`dbt-pm`) avant PR :

- [dbt-labs/dbt-agent-skills](https://github.com/dbt-labs/dbt-agent-skills) — skills officiels (dev + ops)
- [AltimateAI/data-engineering-skills](https://github.com/AltimateAI/data-engineering-skills) — skills dev dbt
- [kyle-chalmers/dbt-agentic-development](https://github.com/kyle-chalmers/dbt-agentic-development) — skills dont auditing

## Licence & contributions

[MIT](LICENSE). Forks et PR bienvenus.

---

<div align="center">

**Construit par [Hyperstack](https://hyperstack.studio)** — efficacité opérationnelle : No-Code, Data & IA.

Un projet dbt qui coûte trop cher ou dont tu ne fais plus confiance aux chiffres ?
👉 [On en parle.](https://hyperstack.studio)

</div>
