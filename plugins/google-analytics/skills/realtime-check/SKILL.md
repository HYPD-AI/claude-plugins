---
name: realtime-check
description: Check what is happening on a website right now with Google Analytics 4 realtime data. Use when the user asks who is on the site now, wants to watch a launch, campaign or newsletter send, or wants to see whether an event or tag arrives in GA4.
---

# Realtime check

1. Call `ga4_list_account_summaries` and copy the property's id, `properties/<digits>`, from its row. If several properties match, ask which one.
2. Call `ga4_run_realtime_report`. It covers the last 30 minutes unless `minute_ranges` says otherwise. Realtime has its own fields:
   - Metrics such as `activeUsers`, `screenPageViews`, `eventCount` and `keyEvents`.
   - Dimensions such as `unifiedScreenName`, `country` and `deviceCategory`, at most 4 per report.
   - Fields from standard reports, such as `sessions`, `totalRevenue` and `sessionSourceMedium`, are rejected here.
3. Pick the report by the question:
   - Who is on the site: `activeUsers` by `unifiedScreenName`, then by `country` or `deviceCategory`.
   - Does an event arrive: `eventCount` by `eventName`. Ask the user to trigger the event, wait a minute, and run it again.
   - Before and after a send: two `minute_ranges`, such as the last 5 minutes and the 25 before.

## Report

Give the numbers with the window they cover. An event that shows up here reaches GA4, which doesn't prove its parameters are right or that it is marked as a key event. An event that is missing may be blocked by consent settings or an ad blocker on the test device, so a missing event is a reason to check the tag, not proof it is broken. Realtime shows no traffic sources or campaigns. For those, use a standard report once the day has processed.
