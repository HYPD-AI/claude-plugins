---
name: performance-max-review
description: Review Performance Max campaigns in Microsoft Ads (Bing Ads). Reads asset groups with their numbers, texts, images and search themes, and edits or adds them. Use when the user asks how PMax performs on Microsoft or Bing, what an asset group is missing, or wants to change or add one.
---

# Performance Max review

1. Call `msads_list_accounts` and copy the Account's `account_id`. If several Accounts match, ask which one. An `account_status` other than `Active` means nothing serves. Report that first.
2. Call `msads_list_campaigns`. Performance Max campaigns have the `CampaignType` `PerformanceMax`.
3. Call `msads_get_asset_group_performance` for the last 30 full days. It covers every Performance Max campaign of the Account. An asset group without a row had no activity.
4. Call `msads_list_asset_groups` with the `campaign_id` for status, review verdict, texts, images and search themes.
5. Check that a conversion goal records, with `msads_list_conversion_goals`. Performance Max bids to conversions, so without one its bidding has nothing to learn from.

## What to look for

- Asset groups with spend and few conversions next to ones that convert, in the same campaign.
- Asset groups below Microsoft's upper limits: 15 headlines, 5 long headlines, 5 descriptions. More distinct texts give Microsoft more to combine.
- Missing image shapes. `images` lists each one with its role. Landscape and square are required. Portrait, wide and logos open more placements.
- An `editorialStatus` other than `Active`.
- Headlines that repeat each other.
- `FinalUrlExpansionOptOut` false in the campaign's `Settings`. Microsoft may then send traffic to other pages of the domain.

## Report

A table of asset groups with status, spend, conversions and cost per conversion. Then the findings, each with the asset group's name. Say what the tools can't show: numbers per asset, an ad strength, and where the ads ran. Money is in the Account's currency.

## Change an asset group

`msads_draft_asset_group_changes` edits an asset group or adds one to an existing Performance Max campaign. Image ids come from `msads_list_images`. The tools can't upload images, so a missing shape has to be added in Microsoft Advertising first. Search themes can be read, not changed.

Write texts only from facts that the user or the landing page states, and ask for the ones you lack.

1. Call the draft tool.
2. Show the user the whole `diff` as current and proposed, every text in full, with every warning. Ask for a yes.
3. After the yes, call `msads_approve_change_draft`, then `msads_apply_change_draft`.
4. Tell the user what landed, per operation. A new asset group is paused.

Microsoft has no dry run, so it can still refuse a change at the apply. The `next_step` of each answer says what follows. When changes are turned off for the Account, the answer holds a link for its owner. Give it to the user. If the tool list has no change tools, say so and answer from `hypd_search_help`.
