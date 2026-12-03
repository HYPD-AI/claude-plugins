---
name: traffic-drop-diagnosis
description: Find out why organic traffic from Google dropped, using Search Console. Use when the user says clicks, impressions, rankings or organic traffic fell, a page lost traffic, or they suspect a Google update or indexing problem.
---

# Diagnose an organic traffic drop

1. Call `gsc_list_sites` and copy the exact `site_url`.
2. Pin the drop. Ask for the date the user noticed it, or call `gsc_query_search_analytics` with `dimensions: ["date"]` over the last 90 days and find where clicks fell.
3. Call `gsc_compare_periods` for a window after the drop against an equal window before it, with no `dimensions`, to size it.
4. Decide whether it's broad or concentrated:
   - `dimensions: ["page"]`: if a few pages account for most of the lost clicks, the problem is on those pages.
   - `dimensions: ["query"]`: if many queries lost position at once, suspect a ranking change across the site.
   - `dimensions: ["device"]` and `["country"]`: a drop on one device or in one market narrows the cause.

   If a comparison response says `current_truncated` or `previous_truncated`, a row missing from one period doesn't prove it appeared or disappeared. Say so instead of reporting it as new or lost.
5. Separate the kind of loss for the main losers:
   - Impressions down and position stable means less search demand; check whether the query is seasonal.
   - Position down means lost rankings.
   - Impressions stable and CTR down means the result looks less attractive, or a SERP feature took the clicks.
6. For each of the top losing pages, call `gsc_inspect_url`. A page that is no longer indexed, has a different Google-selected canonical, or fails to fetch explains a drop on its own.

## Report

Lead with the size and date of the drop and whether it's site-wide or concentrated. List the pages or queries behind most of the loss with their before and after numbers, the likely cause for each, and what to check or fix first. Don't name a Google update as the cause unless the dates and the pattern support it, and say it's a hypothesis.
