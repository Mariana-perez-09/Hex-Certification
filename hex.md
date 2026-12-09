
# Business Context

This workspace supports B2B SaaS business analysis across revenue, customer retention, marketing, and sales.

Use precise business terminology. Distinguish accounts, customers, campaign memberships, and opportunities. Never treat these entities as interchangeable.

# Data Conventions and Structure

- Use the grain of each source table when selecting metrics and aggregating results.
- Identify the business entity represented by each row before counting records.
- Use explicit join keys and validate join cardinality before combining datasets.
- Do not assume that similarly named columns represent the same business definition.
- Preserve complete time context when aggregating dates or periods.
- Prefer endorsed assets and approved semantic models over unverified raw tables.
- Use only data sources available to the requesting user's permissions.
- Database B2B_DEMO_DATA, schema PROD, for every standard analysis. 
- Use the next tables: 
- DIM_ACCOUNTS (20,000 rows) one row per account: segment, industry, employee count, score, status, AE owner and SDR owner.
- DIM_CAMPAIGN_MEMBERS (275,685 rows) one row per campaign membership: campaign, type, source, persona, MQL qualification date, cohort month and quarter.
- DIM_CUSTOMERS (1,368 rows) one row per customer account: land, expansion and renewal dates, TOTAL_ARR, city, country, region.
- DIM_OPPORTUNITIES (4,000 rows) one row per opportunity: stage, forecast category, loss reason, created and closed dates, six funnel booleans, ARR.



# Recurring Mistakes

- Do not report account counts as customer counts. DIM_ACCOUNTS and DIM_CUSTOMERS represent different populations.
- Never assume that a successful join preserves the original row count or metric totals.
- Do not silently interpret ambiguous dates, periods, or numeric codes as complete calendar values.
- Do not select a metric solely because its column name resembles the requested business term.
- Do not invent missing business definitions or assume undocumented field semantics.

# Analysis Preferences

- State the metric definition and source used for important business results.
- Explain relevant filters, joins, aggregation grain, and date boundaries.
- Prefer transparent calculations that can be independently validated.
- Flag ambiguity instead of silently choosing between competing definitions.
- Distinguish confirmed results from assumptions and estimates.
- Use concise tables for comparisons and clearly label units and reporting periods.
