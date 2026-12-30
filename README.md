# Portfolio & Trustee Risk Analyst

A one-page analyst for a Gauteng sectional title and property managing agent. It reads three CSV exports — the scheme portfolio, the maintenance ticket log and the monthly levy and utility records — and answers four questions from those files only:

1. Which complexes and portfolio managers have the worst open ticket backlog?
2. Which contractors bill above their quote?
3. Which complexes are losing money on water and sitting on old levies?
4. Which schemes should we act on before their AGM?

Built from the "Industry 5: Property Management & Sectional Title" spec in the Gauteng Outreach Pack.

## Running it

Open `index.html`. One self-contained file: no build step, no dependencies, no network calls, no sign-in. The built-in sample (six months, 35 schemes, fictional and clearly labelled) loads first; "Load your own exports" reads your three CSVs in the browser and never uploads them.

## Expected columns

`schemes_portfolio.csv`: scheme_id, scheme_name, suburb, units, portfolio_manager, monthly_mgmt_fee_zar, agm_month
`tickets_maintenance.csv`: ticket_id, date_opened, scheme_id, category, contractor_used, quoted_zar, actual_billed_zar, status, days_open, sla_breached
`levies_utilities.csv`: record_date, scheme_id, levy_billed_zar, levy_collected_zar, arrears_60d_plus_zar, bulk_water_cost_zar, utility_recovered_zar, management_leads_source

Column names are matched loosely (case, spaces and underscores ignored, a few aliases accepted). A file missing a required column is rejected with the column named.

## Rules the page follows

- Ticket age is recalculated from the date opened, not read from days_open.
- Contractor overrun is billed minus quoted on every job that carries a quote, including jobs that came in under.
- The water gap is bulk water cost minus what was recovered; a month with no recovery figure is excluded, not treated as full recovery.
- Arrears are the 60-day-plus levy-account balance in the export, not cash owed to the agent.
- The watchlist counts four measured flags (two or more tickets past 14 days, arrears above R100 000, water gap above R50 000, AGM within three months) and lists a scheme at two. No weighted score is invented.
- No owner, resident or tenant data is used; the exports carry none.

## Note on the spec

The spec asks the app to rank the top five schemes "at risk of trustee churn". Nothing in these exports records churn, trustee complaints or satisfaction, so a churn score would be an invented weighting. The page instead counts the things the exports do measure and says plainly that it is a watchlist, not a prediction.
