
---
name: Marketing Attribution
description: Guidance for marketing attribution, campaigns, campaign members, campaign performance, MQLs, marketing qualified leads, lead generation, conversion rates, campaign sources, personas, and marketing cohorts.
---

# Marketing Attribution

## Canonical sources

- Use `PROD.DIM_CAMPAIGN_MEMBERS` as the starting point for campaign membership and campaign-level marketing analysis.
- Treat each row as a campaign membership record unless the actual schema documents a different grain.
- Use documented campaign type, source, persona, MQL qualification date, cohort month, and cohort quarter fields when relevant.
- Use `PROD.DIM_CUSTOMERS` for customer-level analysis and `PROD.DIM_ACCOUNTS` for account-level analysis.
- Validate the actual relationship between campaign members, customers, and accounts before joining.

## Grain and calculation rules

- Identify whether the requested metric is at campaign, campaign-member, customer, or account grain.
- Count campaign memberships separately from distinct customers, accounts, or leads.
- Use distinct entity counts only when the business question requires unique entities.
- Define the reporting period and cohort boundaries before calculating campaign performance.
- Confirm the documented attribution model before assigning revenue, pipeline, or conversions to campaigns.
- Validate join cardinality before aggregating metrics across campaign memberships and customer or account records.

## Common mistakes to avoid

- Do not treat campaign membership count as unique customer count.
- Do not assume that one customer belongs to only one campaign.
- Do not attribute all customer ARR to a campaign merely because a campaign membership exists.
- Do not invent first-touch, last-touch, or multi-touch attribution rules.
- Do not assume that an MQL qualification date is equivalent to an opportunity creation or conversion date.
- Do not combine monthly and quarterly cohorts without aligning their date boundaries.

## Response expectations

- State the source table, entity grain, reporting period, and counting method.
- Distinguish campaign memberships from unique leads, customers, and accounts.
- Explain the attribution rule used and identify any missing business definitions.
- Flag possible duplication caused by one-to-many relationships.
