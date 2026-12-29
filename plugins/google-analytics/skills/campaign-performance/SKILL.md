---
name: campaign-performance
description: Compare marketing campaigns, channels and traffic sources in Google Analytics 4 by sessions, conversions and revenue. Use when the user asks which campaigns, channels or source/medium pairs perform best, how paid, organic, email or social traffic converts, or how first-touch channels relate to converting sessions.
---

# Campaign and channel performance

1. Call `ga4_list_account_summaries` and copy the property's id, `properties/<digits>`, from its row. If several properties match, ask which one.
2. Pick the period. Default to the last 28 complete days. Add the period before it as a second date range when the user wants a trend.
3. Call `ga4_run_report` with the fields that fit the question:
   - Campaigns and sources: `dimensions: ["sessionCampaignName", "sessionSourceMedium"]` and `metrics: ["sessions", "totalUsers", "conversions", "totalRevenue", "averageSessionDuration"]`, ordered by `sessions` descending.
   - Channels: `dimensions: ["sessionDefaultChannelGroup"]` and `metrics: ["conversions", "totalRevenue", "sessions"]`, ordered by `conversions` descending. Add `sessionCampaignName` to see the campaigns inside each channel.
   - First touch against the converting session: `dimensions: ["firstUserDefaultChannelGroup", "sessionDefaultChannelGroup"]` and `metrics: ["conversions", "totalRevenue", "sessions"]`, ordered by `conversions` descending.
4. Narrow with `dimension_filter` when the user names a channel, for example `sessionDefaultChannelGroup` matching `Paid Search` exactly. Names in parentheses, such as `(direct)`, `(referral)` or `(not set)`, are GA4's own labels and not campaigns. To rank campaigns alone, leave them out with a `notExpression` on `sessionCampaignName` that begins with `(`.
5. For another split, such as campaign by device, take the field names from `ga4_get_metadata`.

## Report

Rank by the metric the user cares about. Point out campaigns with many sessions and few conversions, and the reverse. `conversions` counts key events, and one session can hold several, so report conversions divided by sessions as conversions per session, which can pass 1, and not as a conversion rate.

Name the limits that bear on the question. These reports hold no ad spend, cost or ROAS, and no multi-step paths or assisted conversions. The first-touch report groups the same conversions in two ways and compares no attribution models. If a result says `truncated`, or `row_count` is higher than `limit`, say the list is partial.
