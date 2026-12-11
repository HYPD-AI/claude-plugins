---
name: pause-budget-and-bid-changes
description: Pause or enable Google Ads campaigns, ad groups and ads, set daily budgets, and change bid strategies, targets and max CPCs, with the user's approval before anything reaches Google. Use when the user asks to pause or enable something, raise or cut a budget, change the bidding strategy, or set a target CPA, target ROAS or CPC bid.
---

# Pause, budget and bid changes

GAQL field names in this skill show `name`, `id` and `date` in braces, as in `campaign.{name}`. Send them to `gads_run_gaql` without the braces.

A change reaches Google in three steps: a Change Draft, the user's approval, the apply. Google applies nothing before the last one.

1. Call `gads_list_accounts` and copy the Account's `google_ads_id` and currency.
2. Read the current state and the ids:

   ```sql
   SELECT campaign.{id}, campaign.{name}, campaign.status, campaign.bidding_strategy_type,
     campaign.bidding_strategy, campaign.maximize_conversions.target_cpa_micros,
     campaign.maximize_conversion_value.target_roas, campaign_budget.{id},
     campaign_budget.amount_micros, campaign_budget.explicitly_shared,
     campaign_budget.reference_count, metrics.cost_micros,
     metrics.search_budget_lost_impression_share
   FROM campaign
   WHERE segments.{date} DURING LAST_7_DAYS AND campaign.status != 'REMOVED'
   ```

   Ad group and ad ids come from `FROM ad_group` and `FROM ad_group_ad`.
3. Call the draft tool with the operations and a `reasoning` the user will read. Amounts are in the Account's currency, not micros: 40 for 40 EUR a day.

   `gads_draft_status_changes` pauses or enables. Each operation names its level, `campaign`, `ad_group` or `ad`, the ids and the status `ENABLED` or `PAUSED`. There is no remove. A pause stops serving.

   `gads_draft_budget_changes` sets campaigns' daily budgets. The draft finds the budget, the campaign's own or the shared one it draws on. `spend_impact` holds what the draft does to daily and monthly spend.

   `gads_draft_bidding_changes` has three targets:
   - `campaign` sets the campaign's whole strategy: `manual_cpc`, `target_spend` (Maximize Clicks, with an optional `cpc_bid_ceiling`), `maximize_conversions` with an optional `target_cpa`, or `maximize_conversion_value` with an optional `target_roas` as a ratio, where 4 is 400%.
   - `portfolio` changes one target of a shared strategy.
   - `ad_group` sets the ad group's default max CPC.

   Performance Max takes only `maximize_conversions` and `maximize_conversion_value`.
4. Show the user the change. The result has the `draft_id`, a `diff` of each change as current and proposed, Google's dry-run verdict in `validation`, and any `warnings` or `blocked` findings. For a budget, also show `spend_impact`. Ask for a yes.
5. Call `gads_approve_change_draft` with the `draft_id` and the user's reply, word for word, as `user_confirmation`, and the rule of each warning they saw in `acknowledged_warnings`. Don't write the confirmation for them. If the user wants something different, send a new draft with `supersedes_draft_id`.
6. Call `gads_apply_change_draft` with the `draft_id`. HYPD reads the Account again first and stops if it changed since the approval. Each draft applies once.

## Rules the drafts follow

- A draft that enables holds only enables, and a campaign enable is alone in its draft.
- An enable is approved on its own. Other drafts from one request can be approved together with `draft_ids` and one yes.
- A shared budget or a portfolio strategy moves every campaign on it. Such a draft goes through once `acknowledged_campaign_ids` covers all of them. Name those campaigns to the user first.
- Budget drafts run guardrails on spend share, budget use and step size. A campaign that does not use its budget and loses no impressions to it gets a warning, because a raise is unlikely to buy more volume. Pass each warning on in plain words.

A strategy change comes with a `LEARNING_RESET` warning. Smart Bidding starts learning again, and performance can swing for one to two weeks. An undo restores the setting, not the learning. Say so before the user approves. Don't pick a target CPA or ROAS for the user. Propose one from the campaign's last 30 days and show the numbers behind it.

## When a draft is refused

- "Changes are turned off": the Account's owner has to turn them on in HYPD. Call `gads_get_enable_changes_link` and give the user the link. Only the owner can use it.
- `blocked` holds HYPD's own refusal with the reason. Fix the operation and send a new draft with `supersedes_draft_id`.
- A failed or uncertain apply closes the draft. Read the Account again and send a new draft from that state.
- If the change tools are missing from the tool list, say so and answer from `hypd_search_help`.

## After the apply

Say what landed. `gads_list_changes` shows the change, and `gads_draft_revert` undoes it as a draft of its own. The undo of a pause is an enable, approved on its own. Locations, ad schedule, audiences and device bid adjustments have their own tool, `gads_draft_targeting_changes`, with the same three steps. Ask before changing who sees the ads.
