---
name: account-audit
description: Audit a LinkedIn Ads account. Reads campaigns, ad sets, budgets, bidding, targeting, ads and results, and finds what is misconfigured or spends without results. Use when the user asks for a LinkedIn Ads audit or a health check, or what is wrong with their ad account.
---

# Account audit

Campaign Manager says campaign and ad set where the tools say campaign group and campaign. Write the report in Campaign Manager's words.

1. Call `li_list_ad_accounts` and copy the ad account's `account_id` and currency. If several match, ask which one. Report an ad account that isn't active, or is a test account, first.
2. Agree on the window. Default to the last 30 full days. If nothing ran then, say so and use the last 30 days that had spend.
3. Call `li_analytics` with pivot `ACCOUNT`, then `CAMPAIGN`, for spend, clicks, landing page clicks, leads, conversions and reach. The `performance-report` skill says which field is the result for which objective.
4. Read `li_get_campaign_groups`, then `li_get_campaigns` for the ad sets that spent. Page on until the ad sets you read hold 80% of the spend, and name the ones you left out.
5. Read `li_get_creatives` for those ad sets with `campaign_ids`.
6. Find the leaks with the `wasted-spend` skill, and check the results themselves with `leads-and-conversions`.
7. Read who the ads reach with one `li_analytics` call each for `MEMBER_SENIORITY` and `MEMBER_JOB_FUNCTION`. The `audience-breakdown` skill says how to read them.

Call the tools one after another. LinkedIn throttles parallel reads.

## What to look for

The audit is done when each point below has a finding, an "in order" or a "could not check".

- **Delivery.** `servingStatuses` other than `RUNNABLE` on something the user believes is live. Each value names the cause, such as a budget that is used up, an end date in the past, or `CAMPAIGN_AUDIENCE_COUNT_HOLD` for an audience that is too small. A paused campaign stops every ad set in it.
- **Objective and bidding.** `objectiveType` against `optimizationTargetType`. An ad set the user judges by leads or conversions, but that optimizes for reach, impressions or clicks, gets what it asked for.
- **Audience size and saturation.** `audiencePenetration` is the share of the audience reached, as a fraction, and frequency is impressions divided by `approximateMemberReach`. High on both means the ad set shows the same people the same ads. Close to zero means the budget is thin for the audience.
- **Budget spread.** Many ad sets with a few clicks each. None of them can show whether it works.
- **Audience Network.** `offsiteDeliveryEnabled`.
- **Audience expansion.** `audienceExpansionEnabled`. The ad set also reaches members outside its targeting.
- **Overlap.** Ad sets that run at the same time with nearly the same `targetingCriteria`. They bid for the same people.
- **Ads.** Ad sets with one active ad only, and ads whose `review` status is not approved.
- **People.** Spend on seniorities and job functions the user doesn't sell to.
- **Results.** Leads or conversions recorded at all, and how many of the conversions came after a click.

## Report

Start with spend, results and cost per result for the ad account. Then the findings, most money first, each with the ad set's name and the numbers behind it. Close with the three changes to make first, and where in Campaign Manager to make them, since these tools only read.

Keep a finding and a guess apart. LinkedIn clicks are expensive, so an ad set with ten clicks and no lead is not proven waste. Compare ad sets with each other, not with a benchmark from memory.

The tools don't show the Insight Tag, the conversion settings or who changed what. List those as not checked.
