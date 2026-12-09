
---
name: Sales Pipeline
description: Guidance for sales pipeline, opportunities, opportunity ARR, pipeline value, deal stages, closed won, closed lost, sales conversion, win rate, opportunity amounts, and sales performance.
---

# Sales Pipeline

## Canonical sources

- Use `PROD.DIM_OPPORTUNITIES` as the starting point for opportunity-level pipeline analysis.
- Treat each row as an opportunity unless the actual schema documents a different grain.
- Use `ARR` for opportunity-level ARR analysis.
- Do not substitute opportunity ARR for customer-level ARR from `PROD.DIM_CUSTOMERS.TOTAL_ARR`.
- Use documented opportunity stage, status, outcome, creation date, close date, and account relationship fields when available.
- Confirm the semantic model's definitions before interpreting pipeline or sales performance metrics.

## Grain and calculation rules

- Preserve opportunity grain when counting opportunities or aggregating opportunity ARR.
- Define which opportunity stages and statuses qualify as pipeline before calculating pipeline value.
- Distinguish open pipeline from closed-won and closed-lost opportunities.
- Define the reporting date and relevant date field before analyzing pipeline trends.
- Validate join cardinality before combining opportunities with customers or accounts.
- Aggregate opportunity metrics before joining to a one-to-many relationship when necessary.

## Common mistakes to avoid

- Do not count customer or account records as opportunities.
- Do not treat every opportunity as open pipeline.
- Do not include closed-lost opportunities in active pipeline unless explicitly requested.
- Do not interpret opportunity ARR as recognized revenue or customer ARR.
- Do not calculate win rate without a documented numerator, denominator, and population.
- Do not sum opportunity ARR after a join that duplicates opportunity rows.
- Do not assume that a close date and creation date answer the same business question.

## Response expectations

- State the opportunity population, source, aggregation grain, and reporting period.
- Explain stage and status filters used for pipeline calculations.
- Distinguish opportunity ARR, customer ARR, pipeline value, and recognized revenue.
- Flag missing stage definitions or ambiguous sales metrics instead of inventing business rules.
