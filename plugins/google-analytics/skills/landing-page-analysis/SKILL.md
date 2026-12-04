---
name: landing-page-analysis
description: Compare landing pages in Google Analytics 4 by traffic, engagement and conversions. Use when the user asks which pages bring visitors in, which entry pages convert or lose visitors, or where to start with conversion rate optimization.
---

# Landing page analysis

1. Call `ga4_list_account_summaries` and copy the property's id, `properties/<digits>`, from its row. If several properties match, ask which one.
2. Call `ga4_get_landing_page_performance` for the period, by default the last 28 complete days. It returns sessions, users, engagement rate, average session duration, conversions and revenue per landing page, ordered by sessions.
3. Query strings are part of the page, so one page can fill several rows. Add those rows up before comparing pages, and say that you did.
4. Narrow with `dimension_filter` on `landingPagePlusQueryString` when the user asks about a section, such as pages that begin with `/blog/`.
5. For landing pages of one channel, use `ga4_run_report` with `dimensions: ["landingPagePlusQueryString", "sessionDefaultChannelGroup"]`.

## Report

- Pages with many sessions and fewer conversions per session than the site as a whole: the first candidates to improve.
- Pages with few sessions and many conversions per session: candidates for more traffic.
- Pages with a low engagement rate: the page and what visitors expected may not match.

Work out conversions per session as conversions divided by sessions, and compare against the same ratio from `totals`. `conversions` counts key events, and one session can hold several, so the ratio can pass 1. Don't call it a conversion rate. Don't rank pages with a handful of sessions, since a few visits prove nothing. The report returns at most 250 pages per call. If `row_count` is higher, say the list is the top pages by sessions, not all of them.
