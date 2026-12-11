---
name: performance-report
description: Report Google Ads performance for a week, a month or any date range, by Account, campaign, ad group, ad or keyword, against the period before. Use when the user asks how their Google Ads performed, for a weekly or monthly report, or for spend, clicks, conversions, CPA or ROAS numbers.
---

# Performance report

GAQL field names in this skill show `name`, `id` and `date` in braces, as in `campaign.{name}`. Send them to `gads_run_gaql` without the braces.

1. Call `gads_list_accounts` and copy the Account's `google_ads_id`, currency and time zone. If several Accounts match, ask which one.
2. Pick the window. `date_range` takes Google's presets, such as `LAST_7_DAYS`, `LAST_30_DAYS`, `LAST_MONTH` or `LAST_WEEK_MON_SUN`. Any other window takes `start_date` and `end_date` together, both included.
3. Call `gads_get_report`. `report_type` picks the level: `customer` for the whole Account, `campaign`, `ad_group_ad`, `keyword`, `search_term` or `bidding_strategy`. Each row totals the window, highest cost first.
4. For the period before, call the same report again with `start_date` and `end_date` of that period. A preset has no previous-period twin.
5. Add columns with `additional_metrics`, for example `["metrics.conversions_value", "metrics.ctr", "metrics.average_cpc", "metrics.cost_per_conversion"]`.
6. For a daily trend or a split the report lacks, use `gads_run_gaql`:

   ```sql
   SELECT segments.{date}, campaign.{name}, metrics.cost_micros, metrics.impressions,
     metrics.clicks, metrics.conversions, metrics.conversions_value
   FROM campaign WHERE segments.{date} DURING LAST_30_DAYS ORDER BY segments.{date}
   ```

   `segments.device` splits by device and `segments.conversion_action_name` by conversion action. Ad group rows come from `FROM ad_group`.

## Report

Lead with the Account's spend, clicks, conversions, cost per conversion and, when conversions carry a value, value divided by cost. Then the change against the period before, in absolute numbers and percent. Then a table per campaign. Name the two or three campaigns that moved the total.

Keep the arithmetic visible. Cost per conversion is cost divided by `conversions`, and ROAS is `conversions_value` divided by cost. `conversions` counts the actions the Account bids to. `all_conversions` also counts the others, so it is higher. Use `conversions` unless the user asks for all.

Money differs by tool. `gads_get_report` returns micros under dotted keys, so divide `metrics.cost_micros`, `metrics.average_cpc` and `metrics.cost_per_conversion` by 1,000,000. `metrics.conversions_value` is already in the currency. `gads_run_gaql` returns everything in the Account's currency under keys with doubled underscores, such as `metrics__cost`. Report days follow the Account's time zone. Conversions of the last days still rise, because Google books them on the day of the click.

`truncated: true` means the Account had more rows than `limit`. `gads_get_report` and `gads_run_gaql` share a daily query allowance per user. A refusal past it comes with a link. Pass it on.
