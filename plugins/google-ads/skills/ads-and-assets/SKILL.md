---
name: ads-and-assets
description: Write and edit Google Ads responsive search ads, add ad groups, manage sitelinks, callouts and structured snippets, and find disapproved or limited ads, with the user's approval before anything reaches Google. Use when the user asks for new ad copy, to change headlines or a final URL, to add sitelinks or callouts, or why an ad is disapproved.
---

# Ads and assets

GAQL field names in this skill show `name`, `id`, `date` and `ad` in braces, as in `campaign.{name}`. Send them to `gads_run_gaql` without the braces.

A change reaches Google in three steps: a Change Draft, the user's approval, the apply. Google applies nothing before the last one.

## Read first

1. Call `gads_list_accounts` and copy the Account's `google_ads_id`.
2. Ads with their text, strength and approval:

   ```sql
   SELECT campaign.{name}, ad_group.{id}, ad_group.{name}, ad_group_ad.{ad}.{id}, ad_group_ad.status,
     ad_group_ad.ad_strength, ad_group_ad.policy_summary.approval_status,
     ad_group_ad.policy_summary.policy_topic_entries,
     ad_group_ad.{ad}.responsive_search_ad.headlines,
     ad_group_ad.{ad}.responsive_search_ad.descriptions, ad_group_ad.{ad}.final_urls
   FROM ad_group_ad WHERE ad_group_ad.status != 'REMOVED'
   ```

   `gads_get_report` with `report_type: "ad_group_ad"` has each ad's clicks, cost and conversions.
3. Sitelinks, callouts and snippets on campaigns:

   ```sql
   SELECT campaign.{name}, asset.{id}, asset.type, asset.sitelink_asset.link_text,
     asset.callout_asset.callout_text, campaign_asset.status
   FROM campaign_asset
   WHERE asset.type IN ('SITELINK', 'CALLOUT', 'STRUCTURED_SNIPPET')
   ```

   Account and ad group level come from `customer_asset` and `ad_group_asset`.

## Disapproved and limited ads

An `approval_status` other than `APPROVED` means the ad serves less or not at all. `policy_topic_entries` names the policy topic. Report the ad, its ad group, the status and the topic. Say what in the text or on the landing page likely triggers it, and mark that as your reading. Google's verdict is the only one that counts, and these tools can't file an appeal. An edit to a limited or disapproved ad comes with a warning.

## Draft the change

`gads_draft_ad_changes`:
- `edit_ad` changes a responsive search ad in place. `headlines` and `descriptions` are each the whole new list, so send the ones that stay together with the new ones. Fields left out stay as they are, pins included.
- `create_ad` adds a responsive search ad to an existing ad group.
- `create_ad_group` adds an ad group with its keywords and 1 to 3 ads to an existing Search campaign.
- `edit_display_ad` and `edit_demand_gen_ad` change a Display or Demand Gen ad's text.

Search ads take 3 to 15 headlines of up to 30 characters, 2 to 4 descriptions of up to 90, and paths of up to 15. Count the characters before drafting. Everything new lands paused, and a status draft enables it.

`gads_draft_asset_changes` covers sitelinks, callouts and structured snippets:
- `create` makes one and links it where `link_to` names: account, campaign or ad group.
- `edit` changes an asset in the library, and with it everywhere it serves.
- `link` and `unlink` add an existing asset to a place or take it off. Unlinking keeps the asset in the library.

Sitelink text runs up to 25 characters, its two description lines up to 35 and both or neither, callouts 25, snippets 3 to 10 values of 25. An edit to an asset that serves from several places is blocked until `acknowledged_links` covers every place the finding named. Name those places to the user first.

## Approve and apply

1. Call the draft tool with a `reasoning` the user will read.
2. Show the user the `diff` as current and proposed, any `warnings`, and Google's dry-run verdict in `validation`. Show ad text in full, not a summary. Ask for a yes.
3. Call `gads_approve_change_draft` with the `draft_id` and the user's reply, word for word, as `user_confirmation`, and the rule of each warning they saw in `acknowledged_warnings`. Don't write the confirmation for them. If the user wants other wording, send a new draft with `supersedes_draft_id`.
4. Call `gads_apply_change_draft` with the `draft_id`. Each draft applies once.

Write ad copy from what the user and the landing page say. Don't invent prices, discounts, guarantees or claims such as "best" or "#1". Ask for the facts you lack.

## When a draft is refused

- "Changes are turned off": the Account's owner has to turn them on in HYPD. Call `gads_get_enable_changes_link` and give the user the link. Only the owner can use it.
- `blocked` holds HYPD's own refusal with the reason. Fix the operation and send a new draft with `supersedes_draft_id`.
- A failed or uncertain apply closes the draft. Read the ads again and send a new draft from that state.
- If the change tools are missing from the tool list, say so and answer from `hypd_search_help`.

## After the apply

Say what landed and that new ads and ad groups are paused. To start them, draft the enable with `gads_draft_status_changes`. An enable is approved on its own. Google reviews new and edited ads before they serve. `gads_draft_revert` undoes an applied draft. An undo pauses an ad the draft created. It does not remove it.

Images, logos and YouTube videos reach the asset library through `gads_draft_asset_uploads`, an image from a public https URL. Tell the user before they approve that an upload has no undo. Google keeps every asset.
