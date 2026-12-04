---
name: traffic-report
description: Build a weekly or monthly website traffic report from Google Analytics 4. Use when the user asks for a GA4 report, a traffic or analytics summary, how the site did last week or month, or a client-ready update on sessions, users, conversions and revenue.
---

# Website traffic report

1. Call `ga4_list_account_summaries` and copy the property's id, `properties/<digits>`, from its row. If several properties match, ask which one.
2. Pick the period. Default to the last 28 complete days for a monthly report and the last 7 complete days for a weekly one, each against the period of equal length before it. Leave today out: GA4 keeps processing a day for 24 to 48 hours. Days follow the property's time zone, which each report returns under `metadata`.
3. Call `ga4_run_report` with both periods in `date_ranges`, each with a `name` such as `current` and `previous`, `dimensions: ["sessionDefaultChannelGroup"]` and `metrics: ["sessions", "totalUsers", "engagementRate", "conversions", "totalRevenue"]`. Each channel comes back once per period, and the row's `dateRange` field says which. `totals` holds the site totals per period.
4. Call `ga4_get_landing_page_performance` with the same `date_ranges` for the pages where traffic lands.
5. If the user cares about campaigns, call `ga4_get_campaign_performance` with the same `date_ranges`.

## Write the report

- Start with the totals: sessions, users, conversions and revenue with their change, and one sentence on which channel drove it.
- Then a table of channels with both periods and the change.
- Then the top 5 landing pages by sessions, with engagement rate and conversions.
- End with two or three next steps tied to rows in the data, such as a channel that lost sessions or a page with many sessions and few conversions.

State the property, both date windows and the currency, which each report returns under `metadata`. Take totals from `totals`, not from adding rows: Google counts each user once, so rows can add up to more. If a result says `truncated`, or `row_count` is higher than the rows returned, say the table is partial. GA4 numbers are estimates, so small gaps to other tools are normal.
