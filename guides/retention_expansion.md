
---
name: Retention & Expansion
description: Guidance for customer retention, churn, customer expansion, contraction, renewals, customer ARR, net revenue retention (NRR), gross revenue retention (GRR), and recurring revenue changes.
---

# Retention & Expansion

## Canonical source

- Use `PROD.DIM_CUSTOMERS` as the starting point for customer-level retention and expansion analysis.
- The table contains one row per customer.
- Use `TOTAL_ARR` when analyzing the customer-level ARR represented by this table.
- Use the documented customer lifecycle, renewal, expansion, and status fields available in the source or semantic model.
- Do not infer lifecycle definitions from column names alone.

## Grain and calculation rules

- Preserve one-row-per-customer grain when counting customers or aggregating customer-level ARR.
- Define the customer population and reporting period before calculating retention metrics.
- For period-over-period analysis, use consistent cohort and date boundaries.
- Validate whether the source represents current state or historical snapshots before calculating changes over time.
- Confirm the documented business definitions before calculating churn, contraction, expansion, NRR, or GRR.

## Common mistakes to avoid

- Do not treat customer count retention as revenue retention.
- Do not calculate historical ARR changes from a current-state customer table unless historical values are available.
- Do not assume that a renewal date alone indicates a successful renewal.
- Do not classify a customer as churned, retained, or expanded without validating the relevant business rule.
- Do not calculate NRR or GRR using undocumented formulas or incomplete historical data.
- Avoid double-counting customers after joining to one-to-many tables.

## Response expectations

- State the customer population, reporting period, and metric definition.
- Distinguish customer retention from revenue retention.
- Identify the source fields and historical data required for the calculation.
- Flag missing historical snapshots or ambiguous lifecycle definitions rather than inventing results.
