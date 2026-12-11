---
name: performance-drop-diagnosis
description: Find why Google Ads results changed. Sizes a drop or spike in conversions, clicks, cost or CPA and finds the campaign, device, search term or change behind it. Use when the user says conversions dropped, cost per conversion went up, spend jumped, or asks what happened to their Google Ads.
---

# Performance drop diagnosis

GAQL field names in this skill show `name`, `id` and `date` in braces, as in `campaign.{name}`. Send them to `gads_run_gaql` without the braces.

1. Call `gads_list_accounts` and copy the Account's `google_ads_id`. If several Accounts match, ask which one.
2. Fix the two periods: the one with the problem and an equally long one before it. Ask when the user noticed the change if they did not say.
3. Size it. Call `gads_get_report` with `report_type: "customer"` once per period, with `start_date` and `end_date`. State the change in the metric the user named, in absolute numbers and percent.
4. Find the day it started:

   ```sql
   SELECT segments.{date}, campaign.{name}, metrics.cost_micros, metrics.impressions,
     metrics.clicks, metrics.conversions, metrics.conversions_value
   FROM campaign
   WHERE segments.{date} BETWEEN '2026-01-01' AND '2026-01-31'
   ORDER BY segments.{date}
   ```

5. Find where. Call `gads_get_report` with `report_type: "campaign"` for both periods and rank campaigns by their share of the change. Then split the campaigns that moved, with the same date filter:
   - by device, `SELECT campaign.{name}, segments.device, metrics.cost_micros, metrics.clicks, metrics.conversions FROM campaign`
   - by keyword and search term, with `report_type: "keyword"` and `report_type: "search_term"`
   - by conversion action, with `segments.conversion_action_name`. One action falling to zero points to tracking, not to the ads.
6. Find what was changed around the start day. Google keeps 30 days:

   ```sql
   SELECT change_event.change_date_time, change_event.user_email, change_event.client_type,
     change_event.change_resource_type, change_event.resource_change_operation,
     change_event.changed_fields, campaign.{name}
   FROM change_event
   WHERE change_event.change_date_time DURING LAST_14_DAYS
   ORDER BY change_event.change_date_time DESC LIMIT 200
   ```

   `change_event` takes a `change_date_time` filter within the last 30 days and a `LIMIT`. `gads_list_changes` shows what HYPD changed.
7. Check budget and status. A campaign that was paused, ran out of budget or lost its approved ads stops without any other sign. `metrics.search_budget_lost_impression_share` on a campaign query shows the share lost to budget.

## Read the pattern

- Impressions fell and click rate held: reach. Budget, bids, paused parts, disapprovals or less search demand.
- Clicks held and conversions fell: the landing page, the tracking, or different search terms.
- All campaigns moved on the same day: tracking or something outside the Account. One campaign moved: a change in it.

## Report

Say what changed, by how much, since which day, and where it sits. Then the likely cause with the evidence, and what you could not check. A change in the log on the same day is a lead, not proof. Conversions of the last days still rise, because Google books them on the day of the click, so a drop in the last three days may fill in.

The tools read the Account only. They can't see the website, the tag or whether a conversion fired. `gads_run_gaql` returns the Account's currency as `metrics__cost`. `gads_get_report` returns micros.
