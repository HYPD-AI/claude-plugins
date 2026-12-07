---
name: tracking-check
description: Check Meta conversion tracking for an ad account. Reads pixels and their events from browser and Conversions API, custom conversions, and what each ad set optimizes for. Use when the user asks whether the Meta pixel works, why conversions are missing or doubled, what a campaign optimizes for, or for a conversion tracking health check.
---

# Tracking check

1. Call `fb_list_ad_accounts` and copy the ad account's `account_id`.
2. Call `fb_list_pixels` with `include_event_counts: true`. Each of the first 5 pixels on the page gets the events it received over `event_count_days`, 1 to 7 and 7 when left out, split into browser (the pixel) and server (Conversions API). Without the counts, a pixel still shows when it last received an event.
3. Call `fb_list_custom_conversions`. Each one has its pixel, event type such as LEAD or PURCHASE, URL rule, default value, and when it first and last fired. `is_archived` true marks one that was deleted, which Meta archives and keeps listing.
4. Call `fb_get_adsets` with `fields: ["name", "campaign_id", "optimization_goal", "promoted_object", "attribution_spec"]`. `optimization_goal` and `promoted_object` say what each ad set optimizes for. For a website event, `promoted_object` holds the pixel and `custom_event_type`, the event. For instant forms it holds the Page, and results are counted on Facebook, not by the pixel. `attribution_spec` is the ad set's attribution setting.
5. Compare with delivery. Call `fb_insights` with `level: "adset"` for the last 7 days and set the results beside the events the pixel received.

## What to look for

- A pixel with no recent event. Nothing an ad set optimizes for on that pixel can count.
- An event that arrives from the browser only. Without the Conversions API, results are lost to browsers that block the pixel.
- An event that arrives from both with very different counts. Either deduplication is off or one side misses events.
- A custom conversion with no first fire. Its rule never matched an event. An old last fire means it stopped.
- Ad sets that optimize for an event the pixel does not receive, or for a softer event than the campaign's goal.
- Several custom conversions that count the same URL or event.
- Purchases without a value. ROAS needs one.

## Limits

Meta shares a pixel's event counts only with a connection that holds its "Make changes" permission. Without it the result says so. These tools read what Meta received. They don't see the website, the tag setup or the server that sends Conversions API events, and they don't show event match quality. Say what would need a look in Events Manager.

## Report

One line per pixel: its id, the last event, and the events of the last days by browser and server. Then the custom conversions with first and last fire. Then, per campaign, the event its ad sets optimize for and whether the pixel receives it. Findings last, most damaging first.

A new custom conversion is a change. The `audiences-and-targeting` skill covers it.
