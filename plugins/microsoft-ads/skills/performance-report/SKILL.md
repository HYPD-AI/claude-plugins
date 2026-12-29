---
name: performance-report
description: Report Microsoft Ads (Bing Ads) performance for a week, a month or any date range, by Account, campaign, keyword or asset group, against the period before. Use when the user asks how their ads performed, for a weekly or monthly report, or for a number such as spend, CPA or ROAS.
---

# Performance report

1. Call `msads_list_accounts` and copy the Account's `account_id`. If several Accounts match, ask which one. Mention an `account_status` other than `Active`. Nothing serves then.
2. Pick the window. `start_date` and `end_date` are both included. Use full days, and an equally long period right before it for the comparison.
3. Call `msads_get_campaign_performance` once per period. Each row totals one campaign.
4. Go deeper only where the user asks or a campaign moved the total: `msads_get_keyword_performance` for keywords, `msads_get_asset_group_performance` for Performance Max, `msads_get_search_terms` for what people searched.
5. For a trend, set `aggregation` to `Daily`. Rows then carry a `TimePeriod` and there is one per entity and day, so a long window with many campaigns reaches the 1,000 row limit. Split the window when `truncated` is true.

A report runs at Microsoft and can take up to a minute. Call the reports one after another.

## Report

Lead with the Account's spend, clicks, conversions, cost per conversion and, when conversions carry a value, revenue divided by spend. Then the change against the period before, in absolute numbers and percent. Then a table per campaign. Name the two or three campaigns that moved the total.

There is no Account row, so add up the campaign rows. Compute rates from the sums: cost per conversion is `Spend` divided by `Conversions`, click rate is `Clicks` divided by `Impressions`.

- Values are strings, some with a percent sign. An empty string means Microsoft computed nothing, for example a conversion rate with no clicks. Show it as a dash.
- `Conversions` and `Revenue` leave out goals that are excluded from bidding. No column here has them.
- Money is in the Account's currency. The tools don't name it, so ask the user or leave the symbol out.
- Microsoft finishes a day's numbers about three hours later. Leave today out, or say it is partial.

The reports have no split by device, network, location, ad or ad group. Say so when the user asks for one. Keyword rows name their ad group, so an ad group's keyword totals can be added up from them.
