---
name: keywords-and-negatives
description: Add, pause or rebid Microsoft Ads (Bing Ads) keywords, add or remove negative keywords, and build shared negative keyword lists. Use when the user wants to change keywords or keyword bids, block search terms, or create, attach or detach a negative keyword list.
---

# Keywords and negatives

1. Call `msads_list_accounts` and copy the Account's `account_id`.
2. Find the ids through `msads_list_campaigns`, `msads_list_ad_groups` and `msads_list_keywords`. A row of `msads_get_keyword_performance` already holds the campaign, ad group and keyword ids.
3. Pick the tool. `msads_draft_keyword_changes` takes keywords, and negatives for one campaign or ad group. `msads_draft_negative_keyword_list_changes` takes shared lists, for negatives that several campaigns need.
4. Settle the points below, then draft.

## Settle before drafting

- **Every new negative.** Tell the user which searches it blocks, and check it against the keywords the campaign bids on. The draft does not check that.
- **Broad negatives, for example from a Google Ads list.** Microsoft takes negatives as `EXACT` or `PHRASE` only. For a single word, a phrase negative blocks the same searches as a broad one. For several words it blocks fewer, because the words must appear together in that order. Tell the user which case they have.
- **Keywords the user did not name.** Propose them with match type and get a yes before drafting.
- **A first max CPC on a keyword.** Once set, it can be changed but not cleared, by an undo either. Tell the user.

## Draft, approve, apply

1. Call the draft tool.
2. Show the user the whole `diff` as current and proposed, with every warning, and ask for a yes.
3. After the yes, call `msads_approve_change_draft`, then `msads_apply_change_draft`.
4. Tell the user what landed, per operation, and that `msads_draft_revert` can undo it.

Microsoft has no dry run, so it can still refuse a change at the apply. The `next_step` of each answer says what follows. When changes are turned off for the Account, the answer holds a link for its owner. Give it to the user. If the tool list has no change tools, say so and answer from `hypd_search_help`.
