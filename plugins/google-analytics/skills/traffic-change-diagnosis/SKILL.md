---
name: traffic-change-diagnosis
description: Find out why website traffic, conversions or revenue dropped or spiked, using Google Analytics 4. Use when the user says sessions, users, sign-ups, sales or revenue fell or jumped, a channel or page lost or gained traffic, or they suspect bots or a tracking problem.
---

# Diagnose a change in traffic or conversions

1. Call `ga4_list_account_summaries` and copy the property's id, `properties/<digits>`, from its row. If several properties match, ask which one.
2. Pin the change. Ask for the date the user noticed it, or call `ga4_run_report` with `dimensions: ["date"]` and `metrics: ["sessions", "conversions", "totalRevenue"]` over the last 90 days, ordered by date, and find where the numbers moved.
3. Size it. Call `ga4_run_report` with two `date_ranges`, a window after the change and an equal window before it that covers the same weekdays, with no dimensions. It returns one row per period.
4. Find where it sits. Repeat the comparison with one dimension at a time:
   - `sessionDefaultChannelGroup`: one channel down points at that source, such as paused campaigns or lost rankings.
   - `landingPagePlusQueryString`, or `ga4_get_landing_page_performance`: a few pages down points at those pages.
   - `deviceCategory` and `country`: a change on one device or in one market narrows the cause.
5. Separate traffic from tracking:
   - Sessions stable and conversions down means the site converts worse, or the conversion event stopped arriving. Check the event with `ga4_run_report` on `dimensions: ["date", "eventName"]` and `metrics: ["eventCount"]`.
   - Every channel down from the same day, close to zero, points at a tracking break more than at a loss of visitors.
   - Sessions up with a low engagement rate, from one country or one source, points at bots or spam more than at real visitors.
   - Events doubled from one day on while sessions stay level points at a tag that fires twice.
   - One paid channel down: `ga4_list_google_ads_links` shows whether Google Ads is still linked to the property.

## Report

Lead with the size and date of the change and whether it is site-wide or concentrated. List the channels or pages behind most of it with their before and after numbers, the likely cause for each, and what to check first. GA4 shows where the change is, not why a channel sent fewer or more visitors: name a cause only as a hypothesis, and say what would confirm it. If a result says `truncated`, a row missing from one period doesn't prove it disappeared.
