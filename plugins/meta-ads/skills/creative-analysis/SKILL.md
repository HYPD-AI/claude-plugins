---
name: creative-analysis
description: Compare Meta ad creatives on Facebook and Instagram and spot creative fatigue. Reads ad-level performance and each ad's copy, call to action, link, image or video. Use when the user asks which ads or creatives work best, which to pause, whether ads are fatigued, or what to test next.
---

# Creative analysis

1. Call `fb_list_ad_accounts` and copy the ad account's `account_id` and currency.
2. Call `fb_insights` with `level: "ad"` for the window, by default the last 30 days. Set `object_id` to one campaign or ad set when the ad account is large. Past about 60,000 characters the last rows are left out, `rows_left_out` counts them, and `narrow_with` names a smaller call.
3. Rank the ads by spend. Compare them inside one ad set or one campaign, where they share audience and budget.
4. For the ads worth a look, the best, the worst and the ones with most spend, call `fb_get_creative` with the `ad_id`. It returns headline, primary text, call to action, destination link and the images or video, with up to 12 thumbnails as images. `preview_url` opens the rendered ad. Call it once per ad. It draws on a daily Meta allowance per user, so don't open every ad of a large ad account.
5. For fatigue, read each ad over time. Call `fb_insights` with `level: "ad"`, the ad's id as `object_id` and `time_increment: 7` over the last 8 weeks, or `time_increment: 1` over the last 14 days.

## Reading the numbers

- Fatigue looks like frequency rising while CTR falls and cost per result rises, week over week, on an ad that used to work.
- An ad with high CTR and few results draws clicks that don't convert. Look at the promise in the creative against the landing page.
- Meta gives most of an ad set's budget to the ad it expects to do best. An ad with little spend was not tested, it was passed over.
- Judge on results and cost per result first, CTR second. `key_results` counts each result once.
- A few clicks decide nothing. Say how much spend and how many results stand behind each verdict.

## Report

A table of the ads with spend, results, cost per result, CTR and frequency. Then what the winners share and what the losers share, in the creative itself: the hook, the offer, the format, the call to action. Show the thumbnails of the ads you name. Then a short list of what to pause and what to test next, with the reason.

Reach and frequency count people and don't add up across ads. Media links in `url` expire within hours, `permalink_url` lasts.

To change an ad's text, link, button or media, or to copy an ad into another ad set, use the `ads-and-creative-changes` skill. To pause one, use `pause-budget-and-bid-changes`.
