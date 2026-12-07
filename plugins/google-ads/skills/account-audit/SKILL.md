---
name: account-audit
description: Audit a Google Ads Account. Reads campaigns, settings, budgets, bidding, ads, keywords and conversion tracking, and finds where money is spent without results. Use when the user asks for a Google Ads audit, an account health check, a PPC review, or what is wrong with their Account.
---

# Account audit

1. Call `gads_list_accounts` and copy the Account's `google_ads_id`, with its currency and time zone. If several Accounts match, ask which one.
2. Agree on the window. Default to the last 30 days, `date_range: "LAST_30_DAYS"`.
3. Call `gads_get_report` with `report_type: "campaign"`. Rows come highest cost first with clicks, cost, impressions, conversions and all conversions. Add `additional_metrics`, for example `["metrics.conversions_value", "metrics.ctr", "metrics.search_impression_share"]`, when the audit needs them.
4. Read the settings with `gads_run_gaql`:

   ```sql
   SELECT campaign.id, campaign.name, campaign.status, campaign.advertising_channel_type,
     campaign.bidding_strategy_type, campaign.network_settings.target_search_network,
     campaign.network_settings.target_content_network,
     campaign.geo_target_type_setting.positive_geo_target_type,
     campaign_budget.amount_micros, campaign_budget.explicitly_shared
   FROM campaign WHERE campaign.status != 'REMOVED'
   ```

5. Check what counts as a conversion before judging any campaign. The `conversion-tracking-check` skill has the queries. A campaign that bids to a soft action, such as a page view, looks better than it is.
6. Go one level down where the money is:
   - `gads_get_report` with `report_type: "keyword"` and `report_type: "ad_group_ad"`.
   - `gads_get_report` with `report_type: "search_term"` and `additional_metrics: ["metrics.conversions"]`. The report has no conversions column without it.
   - For Performance Max campaigns, the `performance-max-review` skill.
7. Read ad approval and strength:

   ```sql
   SELECT campaign.name, ad_group.name, ad_group_ad.ad.id, ad_group_ad.status,
     ad_group_ad.ad_strength, ad_group_ad.policy_summary.approval_status
   FROM ad_group_ad WHERE ad_group_ad.status != 'REMOVED'
   ```

## What to look for

- Campaigns, keywords and search terms with cost and no conversions.
- A Search campaign with `target_content_network` true. It also serves on the Display Network.
- `positive_geo_target_type` of `PRESENCE_OR_INTEREST`. The campaign also reaches people outside the target locations who show interest in them.
- Enabled campaigns whose budget limits them. Add `metrics.search_budget_lost_impression_share` to a campaign query with a date filter.
- Ads that are not `APPROVED`, and ad groups with one ad only.
- Conversion actions that count for bidding and recorded nothing, or several that count the same event.

## Report

Start with spend, conversions and cost per conversion for the Account, in the Account's currency. Then the findings, most money first, each with the campaign's name and the numbers behind it. Keep a finding and a guess apart. A campaign with 40 clicks and no conversion is not proven waste.

Money differs by tool. `gads_get_report` returns micros under dotted keys, so divide `metrics.cost_micros` by 1,000,000. `gads_run_gaql` returns the Account's currency under keys with doubled underscores, such as `metrics__cost`. `truncated: true` on a report means the Account had more rows than `limit`. Say so, or raise `limit`.

To act on a finding, use the change skills: `keywords-and-negatives`, `pause-budget-and-bid-changes`, `ads-and-assets`.
