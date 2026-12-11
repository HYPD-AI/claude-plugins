---
name: keywords-and-negatives
description: Add, pause or rebid Google Ads keywords, add or remove negative keywords, and build shared negative keyword lists, with the user's approval before anything reaches Google. Use when the user asks to add keywords, pause keywords, change a keyword bid, add negative keywords, block search terms, or create or attach a negative keyword list.
---

# Keywords and negatives

GAQL field names in this skill show `name`, `id` and `date` in braces, as in `campaign.{name}`. Send them to `gads_run_gaql` without the braces.

A change reaches Google in three steps: a Change Draft, the user's approval, the apply. Google applies nothing before the last one.

1. Call `gads_list_accounts` and copy the Account's `google_ads_id`.
2. Find the ids. Keywords with their ad groups:

   ```sql
   SELECT campaign.{name}, ad_group.{id}, ad_group.{name}, ad_group_criterion.criterion_id,
     ad_group_criterion.keyword.text, ad_group_criterion.keyword.match_type,
     ad_group_criterion.status, ad_group_criterion.negative, ad_group_criterion.cpc_bid_micros
   FROM ad_group_criterion
   WHERE ad_group_criterion.type = 'KEYWORD' AND ad_group_criterion.status != 'REMOVED'
   ```

   Campaign negatives come from `campaign_criterion` with `campaign_criterion.type = 'KEYWORD' AND campaign_criterion.negative = TRUE`. Shared lists come from `shared_set` with `shared_set.type = 'NEGATIVE_KEYWORDS'`, and their keywords from `shared_criterion`.
3. Call the draft tool with the operations and a `reasoning` the user will read.

   `gads_draft_keyword_changes`:
   - `create` adds keywords to an ad group, or negative keywords with `negative` true to an ad group or a campaign.
   - `update` changes a keyword's status or its `cpc_bid`, in the Account's currency, not micros.
   - `remove` takes a negative keyword away. A keyword itself is paused, not removed.
   - `update` and `remove` name a keyword by `criterion_id`, or by its text and match type.

   `gads_draft_negative_keyword_list_changes`:
   - `create_list` makes a shared list from a `list_temp_id`, such as -1, and a name.
   - `add_item` and `remove_item` add and remove its negative keywords, `EXACT`, `PHRASE` or `BROAD`.
   - `attach` and `detach` connect a list to a campaign or take it off. A list is detached, not deleted.
4. Show the user the change. The result has the `draft_id`, a `diff` of each change as current and proposed, Google's dry-run verdict per operation in `validation`, and any `warnings` or `blocked` findings. A keyword that already exists comes back as a `DUPLICATE_KEYWORD` warning. `undo` lists what an undo of this draft would pause or remove, and under `cannot_undo` what it can't bring back. Present the diff, the warnings and the `undo` part, and ask for a yes.
5. Call `gads_approve_change_draft` with the `draft_id` and the user's reply, word for word, as `user_confirmation`, and the rule of each warning they saw in `acknowledged_warnings`. Don't write the confirmation for them. HYPD refuses to apply a draft without it. If the user wants something different, send a new draft with `supersedes_draft_id`.
6. Call `gads_apply_change_draft` with the `draft_id`. HYPD reads the Account again first and stops if it changed since the approval. Each draft applies once. The result says what landed per operation.

## Rules the drafts follow

- A draft that enables keywords holds only enables. Pauses and bid changes go in another draft.
- An enable is approved on its own. Other drafts from one request can be approved together with `draft_ids` and one yes.
- A shared list moves every campaign on it. Such a draft goes through once `acknowledged_campaign_ids` covers all of them. Name those campaigns to the user first.
- Match type matters for negatives. A broad negative blocks every search with all its words, in any order. Say which searches a proposed negative blocks, and check it against the keywords the campaign bids on.

Ask before adding keywords the user did not name. Question keywords that have nothing to do with the business.

## When a draft is refused

- "Changes are turned off": the Account's owner has to turn them on in HYPD. Call `gads_get_enable_changes_link` and give the user the link. Only the owner can use it.
- `blocked` holds HYPD's own refusal with the reason. Fix the operation and send a new draft with `supersedes_draft_id`.
- A failed or uncertain apply closes the draft. Read the keywords again and send a new draft from that state.
- If the change tools are missing from the tool list, say so and answer from `hypd_search_help`.

## After the apply

Say what landed. `gads_list_changes` shows the change, and `gads_draft_revert` undoes it as a draft of its own. An undo removes a negative the draft added and pauses a keyword it added. An undo of a pause enables the keyword, and that undo is approved on its own. A draft that creates a shared list and attaches it in one go reports the attach under `cannot_undo`. To take such a list off a campaign later, draft a `detach`.
