---
name: performance-drop-diagnosis
description: Find why LinkedIn Ads results changed. Sizes a drop or spike in leads, conversions, clicks, spend or cost per lead and finds the campaign, ad set, ad or placement behind it. Use when the user says a LinkedIn Ads number dropped or jumped, or asks why their ads stopped delivering.
---

# Performance drop diagnosis

Campaign Manager says campaign and ad set where the tools say campaign group and campaign. Write the report in Campaign Manager's words.

1. Call `li_list_ad_accounts` and copy the ad account's `account_id` and currency. If several match, ask which one.
2. Fix the two periods: the one with the problem and an equally long one before it, with the same weekdays. Ask when the user noticed the change if they did not say.
3. Size it. Call `li_analytics` with pivot `ACCOUNT` once per period, with spend, impressions, clicks, landing page clicks, leads, conversions and `approximateMemberReach`. State the change in the metric the user named, in absolute numbers and percent.
4. Find where it sits: pivot `CAMPAIGN` once per period. Rank the ad sets by their share of the change.
5. Find the day it started: pivot `CAMPAIGN` with `time_granularity` `DAILY` over both periods, filtered to the ad sets that moved, with `limit` 500. Sort the rows by date.
6. Split the ad sets that moved, once per period: pivot `CREATIVE` for ads, and `CAMPAIGN` with `PLACEMENT_NAME` for the Audience Network.
7. Read the settings of those ad sets with `li_get_object`, and of the campaign above each. `servingStatuses` names what holds delivery back today. `lastModified` in `changeAuditStamps` is the date of the latest change only, without saying what changed.

Call the tools one after another. LinkedIn throttles parallel reads.

The search is done when every ad set behind the change has a cause with evidence, or is reported as open.

## Read the pattern

- Spend fell to nothing: a pause, an end date or a used-up total budget, on the ad set or on the campaign above it.
- Impressions fell and spend held: each impression costs more, from a higher bid, a smaller audience or more competition.
- Reach stalled while impressions went on, and click rate fell: the audience has seen the ads. The `creative-analysis` skill checks for wear.
- Impressions jumped and click rate fell: look for `OFFSITE` in the placement split.
- Landing page clicks held and conversions fell: the landing page or the tracking. The tools can't see either.
- Form opens held and leads fell: the lead form.
- Conversions fell in a period after spend was cut: conversions trail the ads by days or weeks, so look at the spend of the weeks before.

## Report

Say what changed, by how much, since which day, and where it sits. Then the likely cause with the evidence, and what you could not check. There is no change history here, so ask the user what they changed around the start day.

LinkedIn ad accounts often count results in single digits. Three leads against six can be chance. Say so.
