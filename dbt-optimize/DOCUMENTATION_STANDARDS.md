# Documentation Standards

## Couverture cible
- **100%** des modèles ont une description
- **100%** des PK/FK ont une description
- **90%+** des colonnes business-critical décrites
- **100%** des sources documentées avec `loaded_at_field`

## schema.yml — Structure type

```yaml
version: 2

models:
  - name: fct_orders
    description: >
      Fact table des commandes à la granularité commande.
      Sources : Shopify (commandes) + Stripe (paiements).
      Mise à jour : daily via dbt Cloud job "production_daily".
    
    columns:
      - name: order_id
        description: "Primary key. Surrogate key = hash(shop_id, shopify_order_id)"
        tests:
          - unique
          - not_null
      
      - name: customer_id
        description: "FK vers dim_customers"
        tests:
          - not_null
          - relationships:
              to: ref('dim_customers')
              field: customer_id
      
      - name: total_amount
        description: "Montant total TTC en EUR. Inclut shipping, exclut refunds."
        tests:
          - not_null
          - dbt_expectations.expect_column_values_to_be_between:
              min_value: 0
              max_value: 100000
      
      - name: is_refunded
        description: "True si la commande a été intégralement remboursée."
```

## Ce qu'une bonne description de modèle contient
1. **Quoi** : ce que le modèle représente (1 phrase)
2. **Sources** : d'où viennent les données
3. **Granularité** : 1 row = quoi ?
4. **Mise à jour** : fréquence et job
5. **Limitations connues** (optionnel)

## Ce qu'une bonne description de colonne contient
1. **Signification métier** (pas juste le nom technique)
2. **Unité** si applicable (EUR, %, jours)
3. **Inclusions/exclusions** (inclut TVA, exclut refunds)
4. **Source** si ambiguë

## Documentation Notion (externe)

Pour les logiques métier complexes, documenter dans Notion :
- Règles de calcul avec exemples
- Diagrammes de flux de données
- Décisions d'arbitrage (pourquoi tel choix vs un autre)
- Changelog des modifications majeures

Lier dans le schema.yml :
```yaml
  - name: fct_revenue
    description: >
      Revenue consolidée multi-sources.
      Voir documentation détaillée : [Notion](https://notion.so/...)
```

## Anti-patterns documentation
- `description: "orders table"` → ne dit rien de plus que le nom
- `description: "This model contains order data"` → trop vague
- Pas de description du tout sur les colonnes calculées
- Documentation obsolète (décrit un calcul qui a changé)
