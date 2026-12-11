---
name: change-history
description: Show what was changed in a Google Ads Account and undo changes made through HYPD. Use when the user asks what changed in their Account, who changed a budget or a bid, what Claude or HYPD changed, or wants to undo or revert a change.
---

# Change history

GAQL field names in this skill show `name`, `id` and `date` in braces, as in `campaign.{name}`. Send them to `gads_run_gaql` without the braces.

Two sources answer this, and they differ.

- `gads_list_changes` has the Change Drafts made through HYPD: what was proposed, the reasoning, the user's approval in their own words, and what landed.
- `gads_run_gaql` on `change_event` has every change in the Account over the last 30 days, made through HYPD or not, with the user who made it. Google keeps no older history.

## Every change in the Account

1. Call `gads_list_accounts` and copy the Account's `google_ads_id`.
2. Run the query. `change_event` takes a `change_date_time` filter within the last 30 days and a `LIMIT`:

   ```sql
   SELECT change_event.change_date_time, change_event.user_email, change_event.client_type,
     change_event.change_resource_type, change_event.resource_change_operation,
     change_event.changed_fields, campaign.{name}
   FROM change_event
   WHERE change_event.change_date_time DURING LAST_14_DAYS
   ORDER BY change_event.change_date_time DESC LIMIT 200
   ```

3. Add `change_event.old_resource` and `change_event.new_resource` when the user needs the values before and after. They make rows long, so narrow the query first, for example with `change_event.change_resource_type = 'CAMPAIGN_BUDGET'`.
4. Group the rows by day and by what was changed. `client_type` says where a change came from, such as Google's web interface or the API. `limit_reached: true` means more rows exist than the `LIMIT`.

## What HYPD changed

Call `gads_list_changes` with the `google_ads_id`. It returns 10 drafts when `limit` is left out, up to 50, newest first. `draft_status` filters, for example `applied`. `change_history_url` opens the same history in the HYPD app.

A draft with the status `validated` or `approved` was never applied. Only `applied` and `partially_applied` drafts reached Google. If `short_rows` is true, the rows hold no diff. Call again with a smaller `limit`.

## Undo a change

`gads_draft_revert` undoes an applied draft. The undo is a Change Draft of its own and takes the same three steps.

1. Find the `draft_id` in `gads_list_changes`.
2. Call `gads_draft_revert` with the `draft_id` and a `reasoning` the user will read. The draft reads the Account now, so its `diff` shows the current state and the state before.
3. Show the user the `diff` and ask for a yes.
4. Call `gads_approve_change_draft` with the new `draft_id` and the user's reply, word for word, as `user_confirmation`. An undo that enables something is approved on its own, not together with other drafts.
5. Call `gads_apply_change_draft`.

What an undo does: edits go back to what they were, and what the draft created is paused, unlinked or removed. A new campaign, ad group, ad or keyword is paused, not removed. A negative keyword the draft added is removed. Tell the user the limits before they approve.

- An uploaded image or video has no undo. Google keeps every asset in the library.
- An undo of a new conversion action removes it for good.
- Some drafts name parts an undo can't bring back, in `undo.cannot_undo` of the draft's own result. The attach of a shared list created in the same draft is one. Reverse such a part with a new draft, here a `detach`.

An undo that moves a shared budget or a portfolio bid strategy takes `acknowledged_campaign_ids` for every campaign on it. When part of a draft can't be undone in one go, the result names the operations to undo in turn.

Changes made outside HYPD have no undo here. To reverse one, read its old value from `change_event` and draft the opposite change with the matching change skill.
