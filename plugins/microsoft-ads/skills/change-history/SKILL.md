---
name: change-history
description: Show what was changed in a Microsoft Ads (Bing Ads) Account and undo changes made through HYPD. Use when the user asks what changed, who changed it or what HYPD changed, or wants to undo a change.
---

# Change history

`msads_list_changes` answers this from two sources, and they differ.

- The Change Drafts made through HYPD: what was proposed, the reasoning, the user's approval in their own words, and what landed. They come back on every call.
- Microsoft's change history: every change in the Account, made through HYPD or not, with the tool it was made with and the sign-in name of the person who made it. It comes back only with `account_id` and `history_days`.

## Every change in the Account

1. Call `msads_list_accounts` and copy the Account's `account_id`.
2. Call `msads_list_changes` with the `account_id`, `history_days` up to 90 and `limit` 1, so the HYPD drafts leave room for the history. Set `history_limit` to 200 when the user wants the whole period.
3. Group the rows by day and by what was changed.

The history runs about an hour behind, so a change from the last hour may be missing. Rows come newest first. If they fill a `history_limit` of 200, or `rows_left_out` is set, older changes exist that no other call reaches, fewer days included. One call is enough. Say which day the rows go back to, and point the user to the change history in Microsoft Advertising for the rest.

The sign-in names are usually email addresses of the user's colleagues. Name a person only when the user asks who made a change.

## What HYPD changed

Call `msads_list_changes` without `history_days`. `draft_status` filters, for example `applied`.

A draft with the status `validated` or `approved` was never applied. Only `applied` and `partially_applied` drafts are known to have reached Microsoft. On `outcome_unknown`, read the Account to see what landed. If `short_rows` is true, the rows hold no diff. Call again with a smaller `limit`.

## Undo a change

`msads_draft_revert` undoes an applied draft. The undo is a Change Draft of its own.

1. Find the `draft_id` in `msads_list_changes`.
2. Call `msads_draft_revert`.
3. Show the user the whole `diff` as the current state and the state it goes back to, with every warning and the limits below that apply. Ask for a yes.
4. After the yes, call `msads_approve_change_draft`, then `msads_apply_change_draft`. The `next_step` of each answer says what follows. When changes are turned off for the Account, the answer holds a link for its owner. Give it to the user.
5. Tell the user what landed, per operation.

An undo has limits:

- New ads, ad groups and asset groups landed paused, so the undo leaves them as they are. If they were enabled since, undo the draft that enabled them.
- A campaign build has no undo. Pause the campaign with `msads_draft_status_changes` instead.
- A list or an extension HYPD created stays in the library.
- A max CPC on a keyword or an ad group that had none before can't be cleared again.
- An undone bid strategy change restores the setting. What Microsoft's bidding had learned is lost.

Changes made outside HYPD have no undo here. To reverse one, read its old value from the history and draft the opposite change with the matching change skill.
