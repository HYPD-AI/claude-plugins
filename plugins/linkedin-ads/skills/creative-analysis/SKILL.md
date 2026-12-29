---
name: creative-analysis
description: Compare LinkedIn ads and spot creative fatigue. Ranks ads by results, tracks click rate and reach over time, and links LinkedIn's preview of each ad. Use when the user asks which LinkedIn ads or creatives work best, which to pause, whether ads wear out, or to see an ad.
---

# Creative analysis

Campaign Manager says campaign and ad set where the tools say campaign group and campaign. Write the report in Campaign Manager's words.

1. Call `li_list_ad_accounts` and copy the ad account's `account_id` and currency. If several match, ask which one.
2. Call `li_analytics` with pivots `CAMPAIGN` and `CREATIVE` for the window, by default the last 30 full days, with spend, clicks, landing page clicks, results, `averageDwellTime` and `totalEngagements`. The `performance-report` skill says which field is the result for which objective.
3. Compare the ads inside one ad set, where they share audience, bid and objective.
4. Read `li_get_creatives` with the `campaign_ids` for each ad's name, `intendedStatus`, `review` and `servingHoldReasons`. `li_analytics` returns ids only, and the user knows an ad by its name. The same name can sit in several ad sets, so give both.
5. For the best, the worst and the ones with most spend, call `li_get_ad_preview` and give the user the link. The tools return no ad text or image, so ask the user to describe the ad or paste its text before you judge the message.
6. For fatigue, call `li_analytics` with pivot `CREATIVE`, `creative_ids` and `DAILY` over the last 60 days, and add the days up to weeks. For frequency, make one call per 30 days with `approximateMemberReach`.

Call the tools one after another. LinkedIn throttles parallel reads.

## Reading the numbers

- Fatigue is click rate falling week over week while frequency rises, on an ad that used to work. A falling click rate at a steady frequency has another cause.
- With `creativeSelection` `OPTIMIZED` on the ad set, LinkedIn gives most impressions to the ad it expects to do best. An ad with little spend was passed over, not tested. `ROUND_ROBIN` spreads them evenly.
- `averageDwellTime` is the seconds the ad stayed on screen. A long dwell with few clicks means people read and did not act: look at the offer and the call to action.
- Many `clicks` and few `landingPageClicks` mean people open the company page or expand the text, not the link.
- For video, compare `videoViews` with `videoCompletions`. For a carousel, pivot `CARD_INDEX` splits the cards.
- Say how much spend and how many results stand behind each verdict. A few clicks decide nothing.

## Report

A table of the ads per ad set with name, spend, results, cost per result, click rate and dwell time, each with its preview link. Then which ads to pause and what to test next, with the reason. Mark anything about the text or image as coming from the user.

These tools only read. The user pauses or edits an ad in Campaign Manager.
