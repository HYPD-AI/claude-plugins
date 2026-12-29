---
name: ads-and-extensions
description: Write and edit Microsoft Ads (Bing Ads) responsive search ads, add ad groups, manage sitelinks, callouts and structured snippets, and find disapproved ads. Use when the user wants new ad copy, a changed headline or final URL, a new ad group, sitelinks or callouts, or asks why an ad is disapproved.
---

# Ads and extensions

1. Call `msads_list_accounts` and copy the Account's `account_id`.
2. `msads_list_campaigns`, `msads_list_ad_groups` and `msads_list_ads` lead to the ads of one ad group. `msads_list_ad_extensions` has the sitelinks, callouts and structured snippets, and where each one serves.

The tools have no numbers per ad. When the user asks which ad works best, say so. Keyword and campaign numbers can't answer it.

## Disapproved and limited ads

An `EditorialStatus` of `Disapproved` means the ad does not serve. `ActiveLimited` means it serves in some places only. Report the ad, its ad group and the status. The tools return no policy reason, so say what in the text or on the landing page may trigger it and mark that as your reading. The user files an appeal in Microsoft Advertising.

## Write the text

Use only facts that the user or the landing page states, and ask for the ones you lack. That covers prices, discounts, guarantees and claims such as "best". Count the characters of every text against the limits in the draft tool.

For an ad that is serving, let the user choose first. An edit sends it back to Microsoft's review, and it does not serve until the new text passes. A new ad next to it avoids the gap.

## Draft, approve, apply

1. Call `msads_draft_ad_changes` for ads and ad groups, or `msads_draft_extension_changes` for sitelinks, callouts and snippets.
2. Show the user the whole `diff` as current and proposed, every ad text in full, with every warning. Ask for a yes.
3. After the yes, call `msads_approve_change_draft`, then `msads_apply_change_draft`.
4. Tell the user what landed, per operation. New ads and ad groups are paused, so offer the enable, a draft of its own with `msads_draft_status_changes`.

Microsoft has no dry run, so it can still refuse a change at the apply. The `next_step` of each answer says what follows. When changes are turned off for the Account, the answer holds a link for its owner. Give it to the user. If the tool list has no change tools, say so and answer from `hypd_search_help`.
