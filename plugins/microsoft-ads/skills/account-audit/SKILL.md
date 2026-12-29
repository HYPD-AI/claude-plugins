---
name: account-audit
description: Audit a Microsoft Ads (Bing Ads) Account. Reads campaigns, budgets, bidding, targeting, ads, keywords and conversion tracking, and finds where money is spent without results. Use when the user asks for an audit or a health check, or what is wrong with their Account.
---

# Account audit

1. Call `msads_list_accounts` and copy the Account's `account_id`. If several Accounts match, ask which one. An `account_status` other than `Active`, such as `Pause`, means nothing in the Account serves, whatever its campaigns say. Report that first.
2. Agree on the window. Default to the last 30 full days, as `start_date` and `end_date`.
3. Call `msads_get_campaign_performance` for the money, then `msads_list_campaigns` for type, status, budget, languages and bidding. A campaign without a report row had no activity in the window.
4. Check what counts as a conversion before judging any campaign: `msads_list_conversion_goals` and `msads_list_uet_tags`. The `conversion-tracking-check` skill says how to read them. Without a goal that records, every campaign shows zero conversions, and that is a tracking finding, not waste.
5. Go one level down where the money is:
   - `msads_get_keyword_performance`, with quality score and its three parts.
   - `msads_get_search_terms`. The `wasted-spend` skill says how to sort them.
   - For Performance Max campaigns, the `performance-max-review` skill.
6. For the campaigns that spend most, read `msads_list_campaign_targeting`, `msads_list_ad_groups` and, per ad group, `msads_list_ads`. Microsoft limits bursts of calls, so go down the list by spend until the ad groups you read hold 80% of it, and name the ones you left out.
7. Read `msads_list_ad_extensions` and `msads_list_budgets`.

## What to look for

The audit is done when each point below has a finding, an "in order" or a "could not check".

- Campaigns, keywords and search terms with spend and no conversions.
- A location match of `presence_or_interest`. The campaign also reaches people outside the target locations who show interest in them.
- Ad groups on Microsoft's syndicated search partners: `Network` is `OwnedAndOperatedAndSyndicatedSearch` or `SyndicatedSearchOnly`, not `OwnedAndOperatedOnly`. The reports don't split by network, so name the setting, not its cost.
- `AudienceAdsBidAdjustment` on a Search campaign. At -100 the campaign stays off the Microsoft Audience Network. Any other value lets it serve there.
- Ads whose `EditorialStatus` is not `Active`, and ad groups with one active ad only.
- Keywords with spend and a quality score of 5 or lower. The parts say whether the ad, the click rate or the landing page is behind it. `--` means Microsoft computed no score.
- Campaigns with the status `BudgetPaused`. They ran out of budget.
- Search campaigns without sitelinks or callouts.

## Report

Start with spend, conversions and cost per conversion for the Account. Then the findings, most money first, each with the campaign's name and the numbers behind it. Keep a finding and a guess apart. A campaign with 40 clicks and no conversion is not proven waste.

Report values are strings in the Account's currency. The tools don't name that currency, so ask the user or leave the symbol out. When `truncated` or `rows_left_out` is set, say that the numbers are incomplete.

To act on a finding, use the change skills: `keywords-and-negatives`, `pause-budget-and-bid-changes`, `ads-and-extensions`, `targeting-and-settings`.
