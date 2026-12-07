---
name: change-history
description: Show what changed in a Meta ad account and undo changes made through HYPD. Reads Meta's own change log and HYPD's Change Drafts. Use when the user asks what changed, who changed a budget or paused a campaign, what Claude changed, or wants to undo or revert a change.
---

# Change history

Two logs answer different questions.

- `fb_activities` is Meta's own log of every edit in an ad account, whoever made it, in Ads Manager, through HYPD or elsewhere. A row names the event, its time, who made it and the object. It holds no old or new values.
- `fb_list_changes` lists the Change Drafts made through HYPD, newest first: the diff as current and proposed, the reasoning, the user's approval in their own words, and what landed.

## What changed

1. Call `fb_list_ad_accounts` and copy the ad account's `account_id`.
2. Call `fb_activities` with `since` and `until` as `YYYY-MM-DD`. A busy ad account's log is a heavy read for Meta, so keep the window short and `page_size` small, and page with `next_page_token`.
3. For what was changed through HYPD, call `fb_list_changes` with the `account_id`. `draft_status` filters, for example `"applied"`. `limit` is 10 when left out, up to 50. `change_history_url` opens the same history in the HYPD app.
4. For the state now, read the object with `fb_get_object`.

Rows name the people who made changes. Report them as the log has them and don't guess at anyone the log does not name.

## Undo a change made through HYPD

An undo is a Change Draft of its own, with the same three steps.

1. Find the applied draft's `draft_id` in `fb_list_changes`.
2. Call `fb_draft_revert` with the `draft_id` and a `reasoning`. The draft reads the ad account now, so its diff shows the current state and what it goes back to.
3. Show the user the diff and any warnings, and ask for a yes.
4. Call `fb_approve_change_draft` with the `draft_id` and the user's reply, word for word, as `user_confirmation`. Then call `fb_apply_change_draft`.

What an undo does:

- A status, budget, bid strategy, ad creative or ad set targeting goes back to what it was. A cap or ROAS floor the target did not have before stays, and Ads Manager clears it.
- What a build or a copy created is archived.
- A new audience or custom conversion is deleted, and a renamed one renamed back. A draft that did both is undone in two drafts.
- The undo of a pause is an enable, and an enable is approved on its own.
- An undo that moves a campaign budget (CBO) names its ad sets, and goes through once `acknowledged_adset_ids` lists them.

What has no undo: an archive and a delete. Meta lets an archived campaign, ad set or ad only be deleted, not paused or turned on again. Meta keeps nothing of a deleted audience, and archives a deleted custom conversion. A change made outside HYPD has no stored state to go back to. Make the opposite change as a new draft with the matching change skill.

An undo restores the setting, not what happened meanwhile. Spend stays spent, and an ad set that restarted learning keeps learning.
