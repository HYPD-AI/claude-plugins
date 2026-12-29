---
name: pause-budget-and-bid-changes
description: Pause or enable Microsoft Ads (Bing Ads) campaigns, ad groups and ads, set daily budgets, and change bid strategies, targets and max CPCs. Use when the user wants to pause or enable something, raise or cut a budget, change how a campaign bids, or set a target CPA or target ROAS.
---

# Pause, budget and bid changes

1. Call `msads_list_accounts` and copy the Account's `account_id`. With an `account_status` other than `Active`, such as `Pause`, nothing serves, so an enable or a bigger budget has no effect yet. Tell the user.
2. Read the current state with `msads_list_campaigns`: status, `DailyBudget`, `BudgetId` and `BiddingScheme`. A `BudgetId` means a shared budget, and `msads_list_budgets` has its amount and campaigns. `msads_list_bid_strategies` has the portfolio strategies and theirs. Ad group and ad ids come from `msads_list_ad_groups` and `msads_list_ads`.
3. Pick the tool: `msads_draft_status_changes`, `msads_draft_budget_changes` or `msads_draft_bidding_changes`. Keywords belong to the `keywords-and-negatives` skill, asset groups to `performance-max-review`.

## Choose a target with the user

When the user names no number, propose a target CPA or ROAS from the campaign's last 30 days, show the numbers behind it, and let the user decide. Microsoft asks for at least 30 conversions in 30 days before a target can hold, and for steps of 15% or less. Conversion bidding also needs a goal that records, which `msads_list_conversion_goals` shows.

A first max CPC on an ad group can be changed later but not cleared, by an undo either. Tell the user before drafting one.

## Draft, approve, apply

1. Call the draft tool.
2. Show the user the whole `diff` as current and proposed, with every warning and, for a budget, the `spend_impact`. Ask for a yes.
3. After the yes, call `msads_approve_change_draft`, then `msads_apply_change_draft`.
4. Tell the user what landed, per operation, and that `msads_draft_revert` can undo it.

Microsoft has no dry run, so it can still refuse a change at the apply. The `next_step` of each answer says what follows. When changes are turned off for the Account, the answer holds a link for its owner. Give it to the user. If the tool list has no change tools, say so and answer from `hypd_search_help`.
