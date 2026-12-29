---
name: performance-drop-diagnosis
description: Find why Microsoft Ads (Bing Ads) results changed. Sizes a drop or spike in conversions, clicks, spend or CPA and finds the campaign, keyword, search term or change behind it. Use when the user says a number dropped or jumped, or asks what happened to their Microsoft Ads.
---

# Performance drop diagnosis

1. Call `msads_list_accounts` and copy the Account's `account_id`. If several Accounts match, ask which one.
2. Fix the two periods: the one with the problem and an equally long one before it, with the same weekdays. Ask when the user noticed the change if they did not say.
3. Size it. Call `msads_get_campaign_performance` once per period and add up the rows. State the change in the metric the user named, in absolute numbers and percent. Rank campaigns by their share of the change.
4. Find the day it started: the same report over both periods with `aggregation: "Daily"`.
5. Split the campaigns that moved, once per period: `msads_get_keyword_performance` and `msads_get_search_terms` for Search, `msads_get_asset_group_performance` for Performance Max.
6. Find what was changed around the start day. Call `msads_list_changes` with the `account_id`, `history_days` up to 90, `history_limit` 200, and `limit` 1 so the HYPD drafts leave room for the history. It reads every change in the Account, made through HYPD or not, and can take a minute. The history runs about an hour behind. It comes newest first and is cut at 200 rows or fewer, so on a busy Account it may not reach the start day. Say so then.
7. Check the `account_status` from step 1. Anything but `Active`, such as `Pause`, stops the whole Account. Then check status and budget on `msads_list_campaigns`. A campaign that is `Paused`, `BudgetPaused` or `Suspended` stops without any other sign.
8. When conversions fell and clicks did not, read `msads_list_conversion_goals` and `msads_list_uet_tags`. A tracking status of `NoRecentConversions` or `TagInactive` points to tracking, not to the ads.

The search is done when every campaign behind the change has a cause with evidence, or is reported as open.

## Read the pattern

- Impressions fell and click rate held: reach. Budget, bids, paused parts, disapproved ads or less search demand.
- Clicks held and conversions fell: the landing page, the tracking, or different search terms.
- All campaigns moved on the same day: tracking or something outside the Account. One campaign moved: a change in it.

## Report

Say what changed, by how much, since which day, and where it sits. Then the likely cause with the evidence, and what you could not check. A change in the log on the same day is a lead, not proof.

With few conversions a drop can be chance. Eight against twelve proves nothing. Say so.

The tools read the Account only. They can't see the website or whether a conversion fired. The reports have no split by device, network or location and no impression share, so those causes stay open. Money is in the Account's currency.
