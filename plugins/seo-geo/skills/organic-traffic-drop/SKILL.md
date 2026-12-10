---
name: organic-traffic-drop
description: Find out why organic traffic from Google dropped, using Search Console, the live results page and GA4. Use when the user says organic clicks, impressions or rankings fell, a page lost traffic, or they suspect a Google update, an AI Overview or a competitor took their clicks.
---

# Diagnose an organic traffic drop

1. Call `seo_gsc_list_sites` and copy the exact `siteUrl`. `sc-domain:example.com` and `https://example.com/` are different properties. An empty list means Search Console isn't connected. Use the `hypd-get-started` skill.
2. Pin the drop. Ask for the date the user noticed it, or call `seo_gsc_query_search_analytics` with `dimensions: ["date"]` over the last 90 days and find where clicks fell.
3. Call `seo_gsc_compare_periods` for a window after the drop. The previous period defaults to the equal window before it. Rows come per page, each with `current`, `previous` and `delta`.
4. Decide whether the drop is broad or concentrated:
   - Per page, the default: a few pages with most of the lost clicks put the problem on those pages.
   - `dimensions: ["query"]`: many queries losing position at once points to a ranking change across the site.
   - `dimensions: ["device"]` or `["country"]`: a drop on one device or in one market narrows the cause.

   When `current_truncated` or `previous_truncated` is true, a row with `previous: null` or `current: null` doesn't prove the page appeared or disappeared. Say so instead of reporting it as new or lost. `row_limit` is at most 120 per period.
5. Separate the kind of loss for the main losers:
   - Impressions down and position stable means less search demand. `seo_google_trends` shows whether the topic is seasonal.
   - Position down means lost rankings.
   - Impressions stable and CTR down means the result gets fewer clicks at the same rank.
6. For each of the top losing pages call `seo_gsc_inspect_url`. A `coverageState` other than indexed, a `googleCanonical` that differs from `userCanonical`, or a failed `pageFetchState` explains a drop on its own.
7. For pages with stable rank and falling CTR, call `seo_gsc_page_query_breakdown` with `page` for its main queries, then `seo_serp_results` on the top one or two with `item_types: ["organic", "ai_overview", "featured_snippet", "people_also_ask"]` and `cited_domain`. An AI Overview, a featured snippet or a new competitor above the page explains lost clicks. Each `seo_serp_results` call uses the research allowance, so keep it to the queries that matter.
8. With GA4 connected, `seo_ga4_list_properties` lists each property under `property` (`properties/<digits>`), which the GA4 tools take as `property_id`. `seo_ga4_landing_pages` with a filter on `sessionDefaultChannelGroup` equal to "Organic Search" shows whether the lost sessions converted.

## Report

Lead with the size and date of the drop and whether it's site-wide or concentrated. List the pages or queries behind most of the loss with their before and after numbers, the likely cause for each, and what to check or fix first.

Search Console and GA4 are the user's measured data. Position is an impression-weighted average, not a rank on a given day. Search Console data is final about 3 days behind. Don't name a Google update as the cause unless the dates and the pattern support it, and call it a hypothesis.
