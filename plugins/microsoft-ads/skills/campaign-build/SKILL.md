---
name: campaign-build
description: Build a new Microsoft Ads (Bing Ads) Search or Performance Max campaign with budget, bidding, locations, languages, and its ad groups or asset groups. Use when the user wants to create or launch a Microsoft Ads campaign, or to rebuild a Google Ads campaign in Microsoft Ads.
---

# Campaign build

`msads_draft_campaign_build` builds Search and Performance Max campaigns. For a Shopping or Audience campaign, say that the tools can't build it and stop there.

## Get these from the user

They decide who sees the ads and what they cost. Ask for each one the user did not give, also when their other campaigns suggest an answer.

- Campaign type: Search or Performance Max.
- Daily budget, in the Account's currency.
- Locations and languages.
- Bid strategy, and a target if they want one. `max_clicks` runs without a max CPC cap in a new campaign, and none can be added later. Say so when they pick it.
- Landing page per ad group or asset group.
- For Search, whether the ads may also serve on the Microsoft Audience Network.

Write ad texts only from facts that the user or the landing page states.

## Collect the rest

1. Call `msads_list_accounts` and copy the Account's `account_id`.
2. Call `msads_list_campaigns`. The new name has to be unique in the Account.
3. Call `msads_find_locations` with the place names. One name can match a city, a state and a place in another country, so show the matches and let the user pick. Google's location ids don't work here. The build takes a list of objects, such as `[{"location_id": "190"}]` for the United States.
4. For Performance Max, call `msads_list_images`. It needs at least one landscape and one square image. The tools can't upload any, so a missing one has to be added in Microsoft Advertising first.
5. For a conversion strategy, check with `msads_list_conversion_goals` that a goal records. Without one the bidding has nothing to learn from. Tell the user.

## Draft, approve, apply

1. Call `msads_draft_campaign_build`. A validation error names the field. Fix that field and call the same tool again.
2. Show the user the whole campaign from the `diff`: budget, strategy, locations, languages, every keyword and every ad text, with every warning. Say that a build has no undo and that the tools can't delete a campaign. Ask for a yes.
3. After the yes, call `msads_approve_change_draft`, then `msads_apply_change_draft`.
4. Tell the user what landed. The campaign is paused and spends nothing until it is enabled.

Microsoft has no dry run, so it can still refuse a part at the apply. The `next_step` of each answer says what follows. When changes are turned off for the Account, the answer holds a link for its owner. Give it to the user. If the tool list has no change tools, say so and answer from `hypd_search_help`.

## Before the campaign is enabled

- The build has no field for the Audience Network. To keep a Search campaign off it, draft `audience_network_bid_adjustment` of -100 with `msads_draft_settings_changes`.
- Go through the campaign with the user. Everything in it is active, so enabling the campaign starts it all. The enable is a draft of its own with `msads_draft_status_changes`.
