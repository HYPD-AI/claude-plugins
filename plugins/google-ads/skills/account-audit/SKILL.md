---
name: account-audit
description: Audit a Google Ads Account. Reads campaigns, settings, budgets, bidding, ads, keywords and conversion tracking, and finds where money is spent without results. Use when the user asks for a Google Ads audit, an account health check, a PPC review, or what is wrong with their Account.
---

# Account audit

1. Call `gads_list_accounts` and copy the Account's `google_ads_id`, with its currency and time zone. If several Accounts match, ask which one.
2. Agree on the window. Default to the last 30 days, `date_range: "LAST_30_DAYS"`.
3. Call `gads_get_report` with `report_type: "campaign"`. Rows come highest cost first with clicks, cost, impressions, conversions and all conversions. Add `additional_metrics` when the audit needs them, for example `conversions_value`, `ctr` and `search_impression_share`. Each goes in as a metric name: the word `metrics`, a dot, then the name.
4. Read the settings with `gads_run_gaql`, one query on the `campaign` resource that leaves out campaigns whose `status` is `REMOVED`. In GAQL every field is written as its resource, a dot, then the field. Select:
   - from `campaign`: `id`, `name`, `status`, `advertising_channel_type` and `bidding_strategy_type`
   - from `campaign`, under `network_settings`: `target_search_network` and `target_content_network`
   - from `campaign`, under `geo_target_type_setting`: `positive_geo_target_type`
   - from `campaign_budget`: `amount_micros` and `explicitly_shared`

5. Check what counts as a conversion before judging any campaign. The `conversion-tracking-check` skill has the queries. A campaign that bids to a soft action, such as a page view, looks better than it is.
6. Go one level down where the money is:
   - `gads_get_report` with `report_type: "keyword"` and `report_type: "ad_group_ad"`.
   - `gads_get_report` with `report_type: "search_term"` and the `conversions` metric in `additional_metrics`. The report has no conversions column without it.
   - For Performance Max campaigns, the `performance-max-review` skill.
7. Read ad approval and strength with one query on the `ad_group_ad` resource, again without rows whose `status` is `REMOVED`. Select:
   - from `campaign`: `name`
   - from `ad_group`: `name`
   - from `ad_group_ad`: `status` and `ad_strength`, the ad's `id` under `ad`, and `approval_status` under `policy_summary`

## What to look for

- Campaigns, keywords and search terms with cost and no conversions.
- A Search campaign with `target_content_network` true. It also serves on the Display Network.
- `positive_geo_target_type` of `PRESENCE_OR_INTEREST`. The campaign also reaches people outside the target locations who show interest in them.
- Enabled campaigns whose budget limits them. Add the metric `search_budget_lost_impression_share` to a campaign query with a date filter.
- Ads that are not `APPROVED`, and ad groups with one ad only.
- Conversion actions that count for bidding and recorded nothing, or several that count the same event.

## Report

Start with spend, conversions and cost per conversion for the Account, in the Account's currency. Then the findings, most money first, each with the campaign's name and the numbers behind it. Keep a finding and a guess apart. A campaign with 40 clicks and no conversion is not proven waste.

Money differs by tool. `gads_get_report` returns micros under dotted keys, so divide the `cost_micros` metric by 1,000,000. `gads_run_gaql` returns the Account's currency under keys with doubled underscores, such as `metrics__cost`. `truncated: true` on a report means the Account had more rows than `limit`. Say so, or raise `limit`.

To act on a finding, use the change skills: `keywords-and-negatives`, `pause-budget-and-bid-changes`, `ads-and-assets`.
