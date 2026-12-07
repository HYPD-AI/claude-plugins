---
name: campaign-build
description: Build a new Meta campaign for Facebook and Instagram with ad sets and ads, or add ad sets and ads to an existing campaign, with the user's approval before anything reaches Meta. Use when the user asks to create, launch or set up a campaign, add an ad set, or add new ads to an ad set.
---

# Campaign build

A build reaches Meta in three steps: a Change Draft, the user's approval, the apply. Nothing reaches Meta before the last one.

## Ask first

These have no default. Ask the user, don't infer them from the ad account:

- The objective: `OUTCOME_TRAFFIC`, `OUTCOME_SALES`, `OUTCOME_LEADS`, `OUTCOME_AWARENESS` or `OUTCOME_ENGAGEMENT`.
- Whether the ads fall under a special ad category: housing, employment, financial products and services, or social issues, elections and politics. `special_ad_categories` is `[]` when none applies.
- The budget, and whether the campaign holds it or each ad set does.
- Who to reach: countries, age, gender, interests, audiences, and whether Advantage+ audience is on, `advantage_audience`.
- The Page the ads run from.
- For sales or leads, the pixel and the event to optimize for.
- For targeting that reaches the EU, who benefits from the ads and who pays, `dsa_beneficiary` and `dsa_payor`, unless the ad account has defaults.
- The ads: primary text, link, headline, call to action, and an image or video.

## Read what the build needs

1. `fb_list_ad_accounts` for the `account_id` and currency.
2. `fb_list_pages` for the `page_id`. `fb_list_pixels` for the `pixel_id`.
3. `fb_search_targeting` for interest ids and for region and city keys. `fb_list_custom_audiences` for audience ids.
4. `fb_get_campaigns` and `fb_get_adsets` when building into an existing campaign.

## Draft

Call `fb_draft_campaign_build` with a `reasoning` the user will read.

- A new campaign goes in `campaign`: `name`, `objective`, `special_ad_categories`, and `daily_budget` for an Advantage campaign budget (CBO). Left out, each ad set has its own budget.
- An existing campaign goes in `campaign_id`.
- `ad_sets` holds 1 to 5 new ad sets. Each has a `name`, an `optimization_goal`, `targeting` with `advantage_audience`, its `ads`, and a `daily_budget` only when the campaign has none. For sales and leads it also has `conversion` with `pixel_id` and `event`, such as `PURCHASE` or `LEAD`.
- `existing_ad_sets` adds ads to ad sets that exist, by `adset_id`. Only with `campaign_id`.
- Each ad has a `name` and a `creative`: `page_id`, `link`, `message` for the primary text, optionally `headline`, `description` and `call_to_action`, and one of `image_url`, `image_hash`, `video_url` or `video_id`. Media links are public https links. A video ad needs a `call_to_action`.

The optimization goal follows the objective. Traffic takes `LINK_CLICKS`, `LANDING_PAGE_VIEWS`, `IMPRESSIONS` or `REACH`. Sales takes `OFFSITE_CONVERSIONS` or `VALUE`. Leads takes `OFFSITE_CONVERSIONS`. Awareness takes `REACH`, `IMPRESSIONS` or `AD_RECALL_LIFT`. Engagement takes `POST_ENGAGEMENT`. Budgets are in the ad account's currency, not cents.

## What lands

A new campaign lands paused with everything inside it active. Enabling the campaign starts all of it. In an existing campaign everything new lands paused. Say which case applies before the user approves.

## Approve and apply

1. Show the user the whole build from the `diff`: campaign, ad sets with budget and targeting, ads with their text. Show every entry in `warnings` or `blocked`. Ask for a yes.
2. Call `fb_approve_change_draft` with the `draft_id` and the user's reply, word for word, as `user_confirmation`, and the rule of each warning they saw in `acknowledged_warnings`. Don't write the confirmation for them. Where the draft's `next_step` says HYPD asks the user in a form, pass `summary` instead.
3. Call `fb_apply_change_draft` with the `draft_id`. HYPD reads the ad account again first.
4. Read the result. An apply can land in part, for example a campaign without its ad set, and the result says which operations landed and which did not. Tell the user what exists now before trying again.

Enabling is its own draft with `fb_draft_status_changes`, and a campaign enable is alone in its draft and approved on its own. The `pause-budget-and-bid-changes` skill has the steps. Don't enable a new campaign in the same breath as building it. Let the user look at it first.

## When a draft is refused

- Changes are turned off for the ad account: call `fb_get_enable_changes_link` and give the user the link. Only the owner can use it.
- The connection lacks Meta's "Make changes" permission: the refusal carries the link where the owner grants it.
- `blocked` holds the reason. Fix the build and send a new draft with `supersedes_draft_id`.

## After the apply

`fb_draft_revert` archives what the build created. An archive can't be reversed, so a build that only needs a fix is better changed than undone.
