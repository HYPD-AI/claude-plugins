---
name: wasted-spend
description: Find wasted spend in LinkedIn Ads. Checks ad sets and ads without results, the LinkedIn Audience Network, audience expansion, and money spent on seniorities, job functions or companies outside the target. Use when the user asks where budget leaks or what to cut on LinkedIn.
---

# Wasted spend

Campaign Manager says campaign and ad set where the tools say campaign group and campaign. Write the report in Campaign Manager's words.

1. Call `li_list_ad_accounts` and copy the ad account's `account_id` and currency. If several match, ask which one.
2. Ask who the user sells to, unless they said it: seniorities, job functions, industries, company sizes. Go on without an answer, and mark the findings on people as open then.
3. Take the last 90 full days, or the time with spend if that is shorter. LinkedIn brings few results a week, so a short window shows waste everywhere.
4. **Ad sets and ads.** Call `li_analytics` with pivot `CAMPAIGN`, then `CREATIVE`, and name the ads with `li_get_creatives`. The `performance-report` skill says which field is the result for which objective. List what spent without a result, or at several times the ad account's cost per result.
5. **Placement.** Call `li_analytics` with pivots `CAMPAIGN` and `PLACEMENT_NAME`. `LINKEDIN` is LinkedIn itself, `OFFSITE` the Audience Network. Compare cost per landing page click and cost per result of the two inside each ad set. The Audience Network has a low click rate and cheap impressions, so the click rate alone decides nothing.
6. **Settings.** Read `li_get_campaigns` for `offsiteDeliveryEnabled` and `audienceExpansionEnabled` as they stand today. The placement report shows what ran in the window. A setting that is off now with `OFFSITE` spend in the window was already fixed.
7. **People.** One `li_analytics` call each for `MEMBER_SENIORITY`, `MEMBER_JOB_FUNCTION`, `MEMBER_INDUSTRY`, `MEMBER_COMPANY_SIZE` and `MEMBER_COMPANY`. Look for groups the user doesn't sell to, and for their own company and competitors. The `audience-breakdown` skill says how to read them.

Call the tools one after another. LinkedIn throttles parallel reads.

The search is done when steps 4 to 7 each have an amount, a "nothing found" or a "could not check".

## Waste or not proven

- **Waste:** spend outside the target, spend on a placement that costs more per landing page click or result than the other, an ad set with several times the usual cost per result in spend and no result.
- **Not proven:** an ad set that spent less than one usual cost per result. Say what it would need to spend to tell.
- **Not waste:** a brand awareness ad set without leads. Judge it by reach and by who it reached.

## Report

A table with where the money went, the amount, its share of spend, and what to change, most money first. The amounts overlap, since one euro can sit in a poor ad set, on the Audience Network and on the wrong seniority. Give each its own amount and leave out a grand total.

Name the fix in Campaign Manager for each line: switch off the Audience Network or audience expansion in the ad set, exclude a seniority, job function or company, or pause the ad set or ad. These tools only read, so the user makes the change.
