---
name: campaign-build
description: Build a new Google Ads Search or Performance Max campaign with budget, bidding, locations, languages, ad groups with keywords and ads, or asset groups, with the user's approval before anything reaches Google. Use when the user asks to create, launch or set up a new Google Ads campaign.
---

# Campaign build

GAQL field names in this skill show `name`, `id` and `date` in braces, as in `campaign.{name}`. Send them to `gads_run_gaql` without the braces.

`gads_draft_campaign_build` records a Change Draft for a whole campaign. It reaches Google in three steps: the draft, the user's approval, the apply. The campaign lands paused with everything in it enabled, so enabling the campaign starts it.

## Ask before drafting

These decide who sees the ads and what they cost. Ask the user for each one they did not give. Don't infer them from other campaigns.

- Campaign type: `search` or `performance_max`.
- Daily budget, in the Account's currency.
- Locations and languages.
- Bid strategy, and a target if they want one.
- Landing page per ad group or asset group.
- Whether the campaign contains political advertising aimed at the EU. `contains_eu_political_advertising` has no default, and Google records it as the advertiser's own declaration. It is the user's answer to give.

## Collect the ids

1. Call `gads_list_accounts` and copy the Account's `google_ads_id` and currency.
2. Locations are `geo_target_constant` ids:

   ```sql
   SELECT geo_target_constant.{id}, geo_target_constant.{name}, geo_target_constant.country_code,
     geo_target_constant.target_type
   FROM geo_target_constant
   WHERE geo_target_constant.{name} LIKE 'Berlin%' AND geo_target_constant.status = 'ENABLED'
   ```

   One name can match a city, a state and a place in another country. Show the matches and let the user pick.
3. Languages are `language_constant` ids:

   ```sql
   SELECT language_constant.{id}, language_constant.{name}, language_constant.code
   FROM language_constant WHERE language_constant.code IN ('en', 'de')
   ```

4. Performance Max takes images from the asset library by asset id:

   ```sql
   SELECT asset.{id}, asset.{name}, asset.type, asset.image_asset.full_size.width_pixels,
     asset.image_asset.full_size.height_pixels
   FROM asset WHERE asset.type IN ('IMAGE', 'YOUTUBE_VIDEO')
   ```

   A missing image reaches the library through `gads_draft_asset_uploads` first, as its own draft. An upload has no undo.

## Shapes that get rejected most

- `locations` is a list of objects, each with `geo_target_constant_id` as a digit string and an optional `exclude`. For example `[{"geo_target_constant_id": "2276"}]` for Germany. A bare id, a number or a country name is rejected.
- `languages` is a list of id strings, such as `["1001"]` for German.
- `daily_budget`, `cpc_bid`, `target_cpa` and `cpc_bid_ceiling` are in the Account's currency, not micros. `target_roas` is a ratio, where 4 is 400%.
- `strategy` is an object with a `type`. Search takes `manual_cpc`, `target_spend`, `maximize_conversions` or `maximize_conversion_value`. Performance Max takes only the last two.

## Search

Each ad group has a `name`, `keywords` and 1 to 3 `ads`. A keyword has `text` and `match_type`, `EXACT`, `PHRASE` or `BROAD`. An ad has 3 to 15 `headlines` of up to 30 characters, 2 to 4 `descriptions` of up to 90, each an object with `text`, and a `final_url`. Count the characters before drafting.

Defaults: Google Search only, with `search_partners` and `display_expansion` off, and `location_match` of `presence`, which means people in the locations.

## Performance Max

Each asset group has a `name`, a `final_url`, 3 to 15 `headlines`, 1 to 5 `long_headlines`, 2 to 5 `descriptions` with at least one of 60 characters or fewer, each a plain string, a `business_name`, and `images` by role. `images` needs at least one asset id each under `landscape`, `square` and `logos`. Google's automations are off by default: `final_url_expansion`, `text_asset_automation` and `image_extraction`. Turn one on only when the user asks.

Shopping, Display and Demand Gen builds and Merchant Center feeds are open to some Accounts only. When the tool refuses one, say so. Don't rebuild the request as another type.

## Draft, approve, apply

1. Call `gads_draft_campaign_build` with the `campaign` and a `reasoning` the user will read.
2. Show the user the whole campaign from the `diff`: budget, strategy, locations, languages, every keyword and every ad text. Add `spend_impact`, any `warnings` and Google's dry-run verdict in `validation`. Ask for a yes.
3. Call `gads_approve_change_draft` with the `draft_id` and the user's reply, word for word, as `user_confirmation`. Don't write the confirmation for them. If the user wants something different, send a new draft with `supersedes_draft_id`.
4. Call `gads_apply_change_draft` with the `draft_id`. Each draft applies once. `landed` holds the new campaign's ids.

## After the apply

Say that the campaign exists and is paused, and that it spends nothing until it is enabled. Enabling it is a draft of its own with `gads_draft_status_changes`, alone in its draft and approved on its own. Offer to check the campaign with the user first. An undo with `gads_draft_revert` pauses the campaign and its ad groups. It does not remove them, and the tools can't delete a campaign.

## When a draft is refused

- "Changes are turned off": the Account's owner has to turn them on in HYPD. Call `gads_get_enable_changes_link` and give the user the link. Only the owner can use it.
- An input validation error names the field. Fix that field and call again. Don't switch to another tool or to the browser.
- A failed or uncertain apply closes the draft. Check with `gads_run_gaql` what exists before sending a new one, so the campaign is not built twice.
- If the change tools are missing from the tool list, say so and answer from `hypd_search_help`.
