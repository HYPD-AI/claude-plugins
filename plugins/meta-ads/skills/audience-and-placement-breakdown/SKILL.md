---
name: audience-and-placement-breakdown
description: Break Meta Ads performance on Facebook and Instagram down by age, gender, country, region, placement, device or hour of day. Use when the user asks who their ads reach, which audience or demographic converts, how Facebook compares with Instagram, which placements work, or when during the day ads perform.
---

# Audience and placement breakdown

1. Call `fb_list_ad_accounts` and copy the ad account's `account_id`, currency and time zone.
2. Pick the level and the window. Default to `level: "campaign"` and the last 30 days. Use `object_id` to look at one campaign or ad set.
3. Call `fb_insights` with `breakdowns`. One family per call:
   - Placement: `["publisher_platform"]` for Facebook, Instagram, Messenger and Audience Network, and `["publisher_platform", "platform_position"]` for feed, stories, reels and the rest.
   - People: `["age"]`, `["gender"]` or `["age", "gender"]`.
   - Place: `["country"]`. `["region"]` works only on its own.
   - Device: `["impression_device"]`.
   - Hour of day: `["hourly_stats_aggregated_by_advertiser_time_zone"]`, on its own, in the ad account's time zone.

   Placement and audience splits go in separate calls. Meta does not return them crossed.
4. Compare each slice against the total of the same call: share of spend, share of results, cost per result.
5. To see who an ad set is aimed at, call `fb_get_object` with `object_type: "adset"` and `fields: ["targeting"]`. The breakdown shows who Meta delivered to, the targeting shows who it was allowed to reach.

## Reading the numbers

- A slice with a large share of spend and a small share of results is the finding. A slice with little spend proves nothing.
- With Advantage+ audience or Advantage+ placements, Meta moves budget toward the slices it expects to convert. A cheap slice is often cheap because Meta already buys what it can there. Cutting the expensive slice does not move its budget to the cheap one at the same price.
- Reach and frequency count people. They don't add up across slices.
- Results by age, gender or country follow where the ad was shown, with Meta's attribution setting of each ad set.

## Report

One table per breakdown, highest spend first, with spend, share of spend, results, cost per result and CTR. Name the two or three slices that differ most from the total and by how much. Say which differences rest on enough results to act on.

To act on a finding, the `audiences-and-targeting` skill changes an ad set's locations, age, gender, interests and audiences. Placements can't be changed through these tools. Say so, and name the setting in Ads Manager.
