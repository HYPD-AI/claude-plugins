---
name: landing-page-analysis
description: Compare landing pages in Google Analytics 4 by traffic, engagement and conversions. Use when the user asks which pages bring visitors in, which entry pages convert or lose visitors, or where to start with conversion rate optimization.
---

# Landing page analysis

1. Call `ga4_list_account_summaries` and copy the property's id, `properties/<digits>`, from its row. If several properties match, ask which one.
2. Call `ga4_run_report` for the period, by default the last 28 complete days, with `dimensions: ["landingPage"]` and `metrics: ["sessions", "totalUsers", "engagementRate", "averageSessionDuration", "conversions", "totalRevenue"]`, ordered by `sessions` descending. The `(not set)` row holds sessions without a page view, so leave it out of the ranking.
3. To compare variants of a page, such as tagged links or product options, use `landingPagePlusQueryString`, which has a row per query string.
4. Narrow with `dimension_filter` on `landingPage` when the user asks about a section, such as pages that begin with `/blog/`.
5. For landing pages of one channel, add a `dimension_filter` on `sessionDefaultChannelGroup`.
6. After a filtered report, get the site's own numbers from a second one without the filter.

## Report

- Pages with many sessions and fewer conversions per session than the site as a whole: the first candidates to improve.
- Pages with few sessions and many conversions per session: candidates for more traffic.
- Pages with a low engagement rate: the page and what visitors expected may not match.

Work out conversions per session as conversions divided by sessions, and compare against the same ratio from the site's `totals`. `conversions` counts key events, and one session can hold several, so the ratio can pass 1. Call it conversions per session, not a conversion rate. Rank only pages with enough sessions to judge, and name the minimum you used. If a result says `truncated`, or `row_count` is higher than `limit`, say the list is the top pages by sessions.
