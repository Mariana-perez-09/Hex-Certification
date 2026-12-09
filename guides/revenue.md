
---
name: Revenue & ARR
description: Guidance for revenue, ARR, annual recurring revenue, customer ARR, opportunity ARR, bookings, revenue analysis, and recurring revenue metrics. Use this guide to select the correct source and aggregation grain.
---

# Revenue & ARR

## Canonical sources and metric definitions

- For customer-level ARR and total ARR associated with customers, use `PROD.DIM_CUSTOMERS.TOTAL_ARR`.
- For opportunity-level ARR, use `PROD.DIM_OPPORTUNITIES.ARR`.
- Treat these as different business measures. Select the source based on whether the question concerns customers or opportunities.
- Do not assume that opportunity ARR represents recognized revenue, bookings, or customer-level ARR without an explicit business definition.

## Grain and aggregation

- `DIM_CUSTOMERS` contains one row per customer account. Preserve customer grain when calculating customer-level ARR.
- `DIM_OPPORTUNITIES` contains one row per opportunity. Preserve opportunity grain when analyzing opportunity ARR.
- Aggregate each metric at its native grain before joining it to another entity when a join could multiply rows.
- Validate join keys and cardinality against the actual schema before combining customer and opportunity data.

## Common mistakes to avoid

- Never substitute `DIM_OPPORTUNITIES.ARR` for `DIM_CUSTOMERS.TOTAL_ARR`.
- Never sum customer ARR after a one-to-many join without first checking for duplication.
- Do not label opportunity ARR as recognized revenue or bookings unless the business definition supports that interpretation.
- Do not invent revenue formulas, date filters, or recognition rules that are not documented in the source or semantic model.

## Response expectations

- Identify whether the requested metric is customer-level or opportunity-level.
- State the source table, aggregation grain, and relevant filters.
- Explain assumptions when the user uses ambiguous terms such as revenue, ARR, bookings, or pipeline.
