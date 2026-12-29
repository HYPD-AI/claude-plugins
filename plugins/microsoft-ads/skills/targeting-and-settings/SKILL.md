---
name: targeting-and-settings
description: Read and change who sees Microsoft Ads (Bing Ads) campaigns, by location, device, ad schedule, language, search partners and the Microsoft Audience Network. Use when the user asks where or when their ads run, or wants to change a location, a device or schedule bid adjustment, a network, a language or a campaign's name.
---

# Targeting and settings

## Read what is set now

1. Call `msads_list_accounts` and copy the Account's `account_id`. An `account_status` other than `Active` means nothing serves now. Tell the user.
2. Read each setting where it lives:
   - Locations, location match, devices and ad schedule: `msads_list_campaign_targeting`, one campaign at a time.
   - `Languages` and `AudienceAdsBidAdjustment`: the campaign's row in `msads_list_campaigns`. At -100 a Search campaign stays off the Microsoft Audience Network.
   - Search partners: `Network` on each ad group's row in `msads_list_ad_groups`. `OwnedAndOperatedOnly` is Microsoft's own sites. `OwnedAndOperatedAndSyndicatedSearch` adds the partners.
   - Audiences the Account has: `msads_list_audiences`. The tools can't attach one to a campaign.

A `location_match` of `presence` reaches people in the locations. `presence_or_interest` adds people who search for the locations or view pages about them.

The reports have no split by device, location, hour or network. Present a change here as a choice about reach, and ask the user for the numbers from Microsoft's own report when the choice depends on cost.

## Change it

`msads_draft_targeting_changes` takes locations, location match, devices and the ad schedule. `msads_draft_settings_changes` takes names, languages, the Audience Network, search partners, ad rotation and ad group dates.

Location ids come from `msads_find_locations` every time. One name can match a city, a state and a place in another country, so show the matches and let the user pick.

1. Call the draft tool with the changes the user named. Ask before adding any other.
2. Show the user the whole `diff` as current and proposed, with every warning, and ask for a yes.
3. After the yes, call `msads_approve_change_draft`, then `msads_apply_change_draft`.
4. Tell the user what landed, per operation, and that `msads_draft_revert` can undo it.

Microsoft has no dry run, so it can still refuse a change at the apply. The `next_step` of each answer says what follows. When changes are turned off for the Account, the answer holds a link for its owner. Give it to the user. If the tool list has no change tools, say so and answer from `hypd_search_help`.
