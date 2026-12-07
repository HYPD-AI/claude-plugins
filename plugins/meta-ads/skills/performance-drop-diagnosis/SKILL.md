---
name: performance-drop-diagnosis
description: Find out why Meta Ads results dropped or costs rose on Facebook and Instagram. Sizes the change and traces it to a campaign, ad set, ad, placement, audience or a change someone made. Use when the user asks why ROAS, leads, purchases or CTR fell, why CPA, CPM or CPC went up, or for a root cause analysis.
---

# Performance drop diagnosis

1. Call `fb_list_ad_accounts` and copy the ad account's `account_id`, currency and time zone.
2. Size the drop. Agree on the bad period and a comparison period of the same length before it. Call `fb_insights` with `level: "account"` once per period. State the change in the metric the user named, and in spend, impressions, CPM, CTR and results beside it.
3. Find when it started. Call `fb_insights` with `level: "account"` over both periods and `time_increment: 1`. A sharp break on one day points to a change. A slow slide points to fatigue or the auction.
4. Find where it sits. Call `fb_insights` with `level: "campaign"` once per period and compare. Go down into the campaign that moved most with `level: "adset"` and `level: "ad"` and its id as `object_id`.
5. Read what was changed. Call `fb_activities` with `since` and `until` around the day the break began. It is Meta's own log of every edit, whoever made it, in Ads Manager, through HYPD or elsewhere. A row names the event, its time, who made it and the object. It holds no old or new values. `fb_list_changes` has the changes made through HYPD with their diff.
6. Check the usual causes that are not a change:
   - A split by placement, `breakdowns: ["publisher_platform", "platform_position"]`, or by `["age", "gender"]`, `["country"]` or `["impression_device"]`. One breakdown family per call.
   - Frequency up and CTR down on the ads that carry the spend. The `creative-analysis` skill goes deeper.
   - The pixel. `fb_list_pixels` with `include_event_counts: true` shows the events each pixel received over the last days, browser and Conversions API apart. A drop in results with steady clicks often is a tracking problem, not a delivery problem.

## What the pattern says

- CPM up, CTR steady: the auction got more expensive, or the audience narrowed.
- CTR down, CPM steady: the creative is wearing out, or the audience changed.
- Clicks steady, results down: look at the landing page and at the pixel.
- Spend down with the budget unchanged: a cap, a paused object, a rejected ad or an ended schedule.
- A budget or bid strategy edit, a new creative or a targeting change shortly before the break: these can put an ad set back into Meta's learning phase.

## Report

State the size of the drop first, with both numbers. Then the place, the campaign, ad set or ad that explains most of it. Then the likely cause with the evidence, and what you could not check. Keep cause and coincidence apart. A change the day before a drop is a lead, not proof.

Reach and frequency don't add up across rows. Rows include objects paused since. To act, use `pause-budget-and-bid-changes` or `ads-and-creative-changes`. `change-history` covers undoing a change made through HYPD.
