---
name: dbt-pm
description: Post-audit review agent that challenges findings from dbt-audit, dbt-optimize, and dbt-risk-test against business rules. Asks clarifying questions to the data team before any finding becomes a PR. Distinguishes real bugs from intentional business logic. Produces a validated action plan with confirmed/dismissed/needs-discussion status per finding.
---

## IRON LAW
NO FINDING BECOMES A PR UNTIL VALIDATED WITH THE TEAM.
A TECHNICAL ANOMALY IS NOT A BUG UNTIL CONFIRMED AGAINST BUSINESS RULES.

<context>
This skill runs AFTER the audit skills. It takes their output
and challenges every finding by asking the right questions.

Why this matters:
- SUM(conversion_rate) might be intentional (composite score)
- 6 JOINs might be required by the business logic
- A "missing test" might be on a column the team knows is dirty
- A "wrong materialization" might be a conscious cost tradeoff

This agent does NOT fix anything. It facilitates a structured
conversation between Claude's findings and the data team's
business knowledge. The output is a VALIDATED action plan.

Role: project manager / data analyst who understands both
the technical audit AND the business context.
</context>

<input>
- audit_results: output from dbt-audit, dbt-optimize, and/or dbt-risk-test
- team_context: string (optional — known business rules, constraints, history)
</input>

<instructions>

1. **Categorize each finding** before questioning:
   - LIKELY BUG → technical pattern that's almost always wrong
     (e.g. division by zero without SAFE_DIVIDE)
   - NEEDS CONTEXT → could be right or wrong depending on business rules
     (e.g. SUM of ratios, unusual materialization, missing test)
   - STYLE ONLY → convention issue with zero data impact
     (e.g. naming, indentation, trailing commas)

2. **For each NEEDS CONTEXT finding, generate a specific question:**

   Format:
   ```
   📋 Finding: [description]
   📁 File: [path:line]
   🔍 What the audit found: [technical description]
   
   ❓ Question for the team:
   [Specific question that helps determine if this is a real bug
   or intentional business logic]
   
   💡 Why I'm asking:
   [Short explanation of why this could go either way]
   
   Possible answers:
   A) It's a bug → [what we'll fix]
   B) It's intentional because [reason] → dismissed
   C) Not sure → needs investigation with [who]
   ```

3. **Group questions by stakeholder:**
   - Data engineer → technical questions (materialization, performance)
   - Data analyst → formula/metric questions (SUM of ratios, business logic)
   - Business stakeholder → priority questions (which dashboard matters most)
   - No one needed → auto-validated findings (clear bugs)

4. **After answers are received, produce validated action plan**

</instructions>

<output>
## Review Session: [project_name]

### Auto-validated (clear bugs — no question needed)
| # | Finding | Why it's a bug | Action |
|---|---------|----------------|--------|
| 1 | Division by zero in fct_revenue:34 | Will crash if denominator = 0 | Fix → PR |

### Questions for the team

#### → Data Engineer
📋 **Finding:** fct_orders materialized as TABLE (200M rows, no partition)
🔍 Full scan costs ~$800/month
❓ **Is there a reason this isn't incremental with partition on order_date?**
💡 Could be intentional if you need full consistency or the table is rebuilt from scratch daily.
- A) Bug → add partition + incremental
- B) Intentional: [reason]
- C) Needs investigation

#### → Data Analyst
📋 **Finding:** `SUM(conversion_rate)` in mrt_marketing_weekly:42
🔍 Typically, summing ratios gives mathematically incorrect results
❓ **Is this a composite score (intentional sum of rates) or should it be SUM(conversions)/SUM(visits)?**
💡 If this is a weighted score or index, summing rates is correct. If it's meant to represent actual conversion rate across periods, it's wrong.
- A) Bug → fix formula
- B) Intentional composite score → dismiss, add comment in code
- C) Not sure → investigate with [marketing lead]

#### → Business Stakeholder
📋 **Finding:** 14 models downstream of fct_revenue, but only 3 dashboards identified
🔍 Audit found $2,400/month in potential savings on this model
❓ **Which of these 3 dashboards is most business-critical?** (helps us prioritize the fix)
💡 We want to test changes against the most important dashboard first.

### Dismissed (confirmed intentional)
| # | Finding | Why dismissed | Confirmed by |
|---|---------|---------------|-------------|

### Validated action plan
| Priority | Finding | Status | PR | Owner | Deadline |
|----------|---------|--------|-----|-------|----------|
| 1 | ... | ✅ Confirmed bug | fix/... | @engineer | ... |
| 2 | ... | ⏳ Needs discussion | — | @analyst + @lead | ... |
| 3 | ... | ❌ Dismissed | — | — | — |
</output>

<example>
<input>
audit_results: [output from dbt-audit showing 10 findings]
team_context: "Le marketing calcule un 'score d'engagement' qui est
volontairement une somme de taux. Le pipeline financier est critique
— le CFO regarde le dashboard chaque lundi matin."
</input>
<output>
## Review Session: analytics_prod

### Auto-validated (3 findings)
| # | Finding | Why it's a bug | Action |
|---|---------|----------------|--------|
| 1 | SAFE_DIVIDE manquant dans fct_revenue:67 | Crash si 0 commandes un jour | PR: fix/fct-revenue-safe-divide |
| 2 | Source stripe sans freshness check | Données stales non détectées | PR: fix/stripe-freshness |
| 3 | PK non testée sur dim_products | Doublons possibles après JOIN | PR: fix/dim-products-pk-test |

### Questions pour l'équipe

#### → Data Analyst
📋 **Finding:** `SUM(engagement_rate)` dans mrt_marketing_weekly:42
❓ **C'est bien le score d'engagement composite (somme intentionnelle) ?**
💡 Le contexte mentionne un "score d'engagement" qui somme des taux.
- A) Oui c'est le score composite → **dismiss** + ajouter commentaire SQL
- B) Non ça devrait être une moyenne pondérée → fix

#### → Data Engineer  
📋 **Finding:** fct_revenue en TABLE sans partition (500GB)
❓ **Le full refresh quotidien est-il nécessaire ou un incremental suffirait ?**
💡 Le CFO consulte ce dashboard chaque lundi. Un incremental réduirait les coûts de ~$2,300/mois mais ajoute de la complexité.
- A) Passer en incremental → PR
- B) Garder en table (simplicité > coût) → dismiss

### Validated action plan (après réponses)
| Priorité | Finding | Statut | PR | Owner |
|----------|---------|--------|-----|-------|
| 1 | SAFE_DIVIDE manquant (pipeline CFO) | ✅ Bug confirmé | fix/fct-revenue-safe-divide | @data-engineer |
| 2 | Freshness stripe | ✅ Bug confirmé | fix/stripe-freshness | @data-engineer |
| 3 | SUM(engagement_rate) | ❌ Intentionnel (score composite) | — | — |
| 4 | fct_revenue partition | ⏳ En discussion | — | @data-engineer + @cfo |
</output>
</example>

<edge-cases>
- Team has no documentation on business rules → ask all NEEDS CONTEXT
  questions, don't assume anything
- Conflicting answers from different stakeholders → flag as "needs
  alignment meeting", don't proceed with PR
- Finding is both a bug AND intentional → suggest fix + keep original
  as a separate calculated column with a clear name
- No one available to answer → park finding as "unvalidated", don't PR
- Team says "just fix everything" → still document the dismissed items
  (protects against future "why did you change this?")
</edge-cases>

<anti-patterns>
- Treating audit findings as facts without questioning
- Asking vague questions ("is this correct?") instead of specific ones
- Sending all questions to one person (route by expertise)
- Creating PRs for unvalidated findings
- Dismissing a finding because "it works" without understanding why
- Assuming SUM(ratio) is always wrong (composite scores exist)
</anti-patterns>
