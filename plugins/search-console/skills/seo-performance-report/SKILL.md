---
name: seo-performance-report
description: Build a weekly or monthly organic search report from Google Search Console. Use when the user asks for an SEO report, a Search Console summary, how organic traffic did last week or month, or a client-ready update on Google rankings.
---

# Organic search performance report

1. Call `gsc_list_sites` and copy the exact `site_url` of the property the user means. If several match, ask which one.
2. Pick the period. Default to the last 28 finalized days for a monthly report and the last 7 finalized days for a weekly one. Search Console data lags about two to three days; use `data_state: "all"` only when the user wants the freshest days, and label those numbers provisional.
3. Call `gsc_compare_periods` with no `dimensions` for site totals: clicks, impressions, CTR and average position against the preceding period of equal length.
4. Call `gsc_compare_periods` again with `dimensions: ["query"]`, then with `["page"]`, to find the biggest gains and losses.
5. If the user cares about markets or devices, repeat with `["country"]` or `["device"]`.

## Write the report

- Start with three lines: clicks, impressions and CTR with their change, and one sentence on what drove it.
- Then the top 5 queries and top 5 pages by clicks gained, and the top 5 by clicks lost.
- End with two or three next steps tied to rows in the data, such as a page that lost position or a query with many impressions and low CTR.

If a comparison response says `current_truncated` or `previous_truncated`, a row missing from one period doesn't prove it appeared or disappeared. Say so instead of reporting it as new or lost.
