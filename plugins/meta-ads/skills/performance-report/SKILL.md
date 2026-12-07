---
name: performance-report
description: Report Meta Ads performance on Facebook and Instagram for a week or a month, by campaign, ad set or ad, against the period before. Use when the user asks for a weekly recap, a monthly report, a daily briefing, how campaigns performed, or spend, ROAS, CPA or CPM over a period.
---

# Performance report

1. Call `fb_list_ad_accounts` and copy the ad account's `account_id`, its currency and its time zone. If several ad accounts match, ask which one.
2. Fix the two periods. A weekly report compares the last 7 complete days with the 7 before. A monthly report compares the last complete calendar month with the one before. Use `since` and `until` as `YYYY-MM-DD`, both inclusive, in the ad account's time zone.
3. Call `fb_insights` once per period with `level: "account"` for the totals.
4. Call `fb_insights` once per period with `level: "campaign"`. For a report by ad set or ad, use `level: "adset"` or `level: "ad"`, and `object_id` to stay inside one campaign.
5. For a trend inside the period, add `time_increment`: `1` for a row per day, `7` per week, `"monthly"` per calendar month.
6. When the user wants metrics outside the standard set, pass `fields`, for example `["spend", "impressions", "reach", "clicks", "ctr", "actions", "action_values", "purchase_roas"]`. `dropped_fields` lists what came back empty. `fb_get_metric_definition` explains a metric and its unit.

## Report

Lead with the ad account's totals for the period and the change against the period before: spend, results, cost per result and, for sales, ROAS. Then a table by campaign, highest spend first, with the same columns and the change. Name what moved most and by how much. Keep the arithmetic visible, for example "cost per lead rose from 18.40 to 23.10 EUR, 26%".

- Money is in the ad account's currency. Name it once.
- `key_results` counts each result once. Don't add up Meta's action types yourself, several of them count the same purchase or lead.
- Reach and frequency count people. They don't add up across campaigns or across days.
- A period with no delivery returns no rows and an `empty_reason`. Say so. It is not an error.
- Attribution follows each ad set's attribution setting. Say that when the user compares the numbers with another tool.

For a long window on a large ad account, `fb_insights_async` runs the same report as a job on Meta's side. One call starts it and returns a `report_run_id`, and a call with `account_id` and that id reads it. A small report can come back `completed` on the first call. Starting a job creates it on Meta's side, so the tool is not read-only.

For why a number moved, use the `performance-drop-diagnosis` skill.
