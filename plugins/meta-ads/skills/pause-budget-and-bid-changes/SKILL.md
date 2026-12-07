---
name: pause-budget-and-bid-changes
description: Pause or enable Meta campaigns, ad sets and ads, set daily or lifetime budgets, change bid strategies, cost caps, bid caps and minimum ROAS, and archive what is no longer needed, with the user's approval before anything reaches Meta. Use when the user asks to pause or turn on ads, raise or cut a budget, scale a campaign, change bidding, or archive campaigns.
---

# Pause, budget and bid changes

A change reaches Meta in three steps: a Change Draft, the user's approval, the apply. Nothing reaches Meta before the last one.

1. Call `fb_list_ad_accounts` and copy the ad account's `account_id` and currency.
2. Read the current state and the ids with `fb_get_campaigns`, `fb_get_adsets` and `fb_get_ads`. Find out where the budget sits. A campaign with an Advantage campaign budget (CBO) holds the budget and the bid strategy, and its ad sets have none of their own. In any other campaign each ad set holds both.
3. Call the draft tool with the operations and a `reasoning` the user will read. Amounts are in the ad account's currency, not cents: 40 for 40 EUR a day.

   `fb_draft_status_changes` pauses or enables. Each operation names its `level`, `campaign`, `adset` or `ad`, its `id` and the `status`, `ENABLED` or `PAUSED`. A pause stops delivery and has an undo.

   `fb_draft_budget_changes` sets a budget. `level: "campaign"` is a campaign budget, `level: "adset"` the ad set's own. Each operation takes exactly one of `daily_budget` or `lifetime_budget`, and a budget keeps its kind. `spend_impact` holds what the draft does to daily and monthly spend.

   `fb_draft_bidding_changes` sets how a campaign or its ad sets bid. A CBO campaign takes `level: "campaign"` with `bid_strategy`. The ad sets of any other campaign take `level: "adset"` with `bid_strategy`, and `bid_amount` for a cap or `roas_floor` for a minimum ROAS as a ratio, where 1.5 is 150%. The strategies are `LOWEST_COST_WITHOUT_CAP`, `LOWEST_COST_WITH_BID_CAP`, `COST_CAP` and `LOWEST_COST_WITH_MIN_ROAS`. A CBO campaign that switches to a cap takes every ad set's cap in `adset_bid_amounts`.

   `fb_draft_archive` archives campaigns, ad sets or ads. Read the next section first.
4. Show the user the change. The result has the `draft_id`, a `diff` of each change as current and proposed, and any `warnings` or `blocked` findings. For a budget, also show `spend_impact`. Ask for a yes.
5. Call `fb_approve_change_draft` with the `draft_id` and the user's reply, word for word, as `user_confirmation`, and the rule of each warning they saw in `acknowledged_warnings`. Don't write the confirmation for them. Where the draft's `next_step` says HYPD asks the user in a form, pass `summary` instead. If the user wants something different, send a new draft with `supersedes_draft_id`.
6. Call `fb_apply_change_draft` with the `draft_id`. HYPD reads the ad account again first and stops if it changed since the approval. Each draft applies once.

## Archive has no undo

Archiving stops delivery like a pause and takes everything inside with it. Meta lets an archived campaign, ad set or ad only be deleted, not paused or turned on again. Offer a pause first. Archive only when the user asks for it by name, and say before they approve that it can't be reversed.

## Rules the drafts follow

- A draft that enables holds only enables, and a campaign enable is alone in its draft.
- An enable is approved on its own. Other drafts from one request can be approved together with `draft_ids` and one yes.
- A campaign budget or a campaign bid strategy moves every ad set in its campaign. With two or more ad sets the draft comes back with a `CBO_FAN_OUT` finding that names them. Name those ad sets to the user, then send the draft again with their ids in `acknowledged_adset_ids`.
- Budget drafts run guardrails on step size and spend. Pass each warning on in plain words.

A budget or bid strategy change can put an ad set back into Meta's learning phase, and performance can swing until it has enough results again. An undo restores the setting, not the learning. Say so before the user approves. Don't pick a cap or ROAS floor for the user. Propose one from the last 30 days and show the numbers behind it.

## When a draft is refused

- Changes are turned off for the ad account: its owner has to turn them on in HYPD. Call `fb_get_enable_changes_link` and give the user the link. Only the owner can use it.
- The connection lacks Meta's "Make changes" permission: the refusal carries the link where the owner grants it.
- `blocked` holds HYPD's own refusal with the reason. Fix the operation and send a new draft with `supersedes_draft_id`.
- A failed or uncertain apply closes the draft. Read the ad account again and send a new draft from that state.
- If the change tools are missing from the tool list, say so and answer from `hypd_search_help`.

## After the apply

Say what landed. `landed` in the result holds each target as Meta reports it after the apply. `fb_list_changes` shows the change, and `fb_draft_revert` undoes a status, budget or bidding change as a draft of its own. The undo of a pause is an enable, approved on its own.
