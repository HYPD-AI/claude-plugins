---
name: campaign-performance
description: Compare marketing campaigns, channels and traffic sources in Google Analytics 4 by sessions, conversions and revenue. Use when the user asks which campaigns, channels or source/medium pairs perform best, how paid, organic, email or social traffic converts, or how first-touch channels relate to converting sessions.
---

# Campaign and channel performance

1. Call `ga4_list_account_summaries` and copy the property's id, `properties/<digits>`, from its row. If several properties match, ask which one.
2. Pick the period. Default to the last 28 complete days. Add the period before it as a second date range when the user wants a trend.
3. Choose the report by the question:
   - Campaigns and sources: `ga4_get_campaign_performance` returns sessions, users, conversions, revenue and average session duration by campaign and source/medium.
   - Channels: `ga4_get_conversions_by_channel_and_campaign` returns conversions, revenue and sessions by default channel group and campaign.
   - First touch against the converting session: `ga4_compare_first_and_session_channels` groups conversions by the channel that first brought the user and the channel of the session.
4. Narrow with `dimension_filter` when the user names a channel, for example a filter on `sessionSourceMedium` containing `cpc` for paid search.
5. For a split the presets lack, such as campaign by device, use `ga4_run_report` with field names from `ga4_get_metadata`.

## Report

Rank by the metric the user cares about. Point out campaigns with many sessions and few conversions, and the reverse. `conversions` counts key events, and one session can hold several, so conversions divided by sessions is conversions per session and can pass 1. Don't call it a conversion rate.

Say what these reports are not. They hold no ad spend, cost or ROAS. `ga4_compare_first_and_session_channels` compares two ways of grouping the same conversions, not attribution models, and no report here shows multi-step paths or assisted conversions. Rows named `(not set)` or `(direct)` are GA4's own labels for traffic it couldn't assign. Each preset returns at most 250 rows per call, and `totals` covers the whole report.
