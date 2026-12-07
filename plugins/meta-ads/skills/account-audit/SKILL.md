---
name: account-audit
description: Audit a Meta ad account on Facebook and Instagram. Reads campaigns, ad sets, ads, budgets, bidding, delivery and Meta's own recommendations, and finds where money is spent without results. Use when the user asks for a Meta Ads audit, a Facebook Ads audit, an account health check, or what is wrong with their ad account.
---

# Account audit

1. Call `fb_list_ad_accounts` and copy the ad account's `account_id`, `act_` followed by digits, with its currency and time zone. If several ad accounts match, ask which one.
2. Agree on the window. Default to the last 30 days, `date_preset: "last_30d"`.
3. Call `fb_insights` with `level: "account"` for the totals, then `level: "campaign"`. Rows hold spend, impressions, reach, frequency, clicks, CTR, CPC, CPM, conversions and ROAS. `key_results` counts each result once.
4. Read the structure with `fb_get_campaigns` and `fb_get_adsets`. They hold settings, not numbers: objective, status, budgets, bid strategy, optimization goal and schedule. Fields without a value are left out of a row, and `fields` picks others. An ad set inside a campaign with an Advantage campaign budget (CBO) has no budget of its own.
5. Go one level down where the money is. Call `fb_insights` with `level: "adset"` and `level: "ad"`, and `object_id` set to the campaign to keep the report small.
6. For the ad sets that spend most, read the targeting with `fb_get_object`, `object_type: "adset"` and `fields: ["targeting"]`.
7. Call `fb_get_recommendations` with the ad account's id as `object_id` and `level: "account"`. It returns Meta's own suggestions and Opportunity Score. Meta gives none for an object that is paused or not delivering, and `empty_reason` says so.
8. Check what the ad sets optimize for before judging any campaign. The `tracking-check` skill has the calls.

## What to look for

- Campaigns, ad sets and ads with spend and no results.
- Ad sets that optimize for a soft event, such as link clicks or landing page views, in a campaign meant to sell or collect leads. `fb_get_adsets` with `fields: ["name", "optimization_goal", "promoted_object"]` shows the event each ad set optimizes for.
- Frequency that climbs while CTR falls. The `creative-analysis` skill goes deeper.
- Many ad sets with small budgets in one campaign. Each one needs results to leave Meta's learning phase.
- Ad sets with one ad only.
- A cost cap, bid cap or minimum ROAS that keeps an ad set from spending its budget.
- Audiences that overlap across ad sets of the same campaign.

## Report

Start with spend, results and cost per result for the ad account, in the ad account's currency. Then the findings, most money first, each with the campaign's or ad set's name and the numbers behind it. Keep a finding and a guess apart. An ad set with 40 clicks and no purchase is not proven waste.

Reach and frequency count people, so they don't add up across rows. Attribution follows each ad set's attribution setting, so say that before comparing with another platform or with GA4. Rows include objects paused since. Meta's suggestions are Meta's, not a finding of the audit. Show the numbers that support or contradict each one.

When a report says `rows_left_out` above 0, the result was cut. `narrow_with` names a smaller call. To act on a finding, use the change skills: `pause-budget-and-bid-changes`, `ads-and-creative-changes`, `audiences-and-targeting`.
