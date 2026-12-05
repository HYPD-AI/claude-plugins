---
name: tag-changes
description: Create or edit a tag, trigger or variable in a Google Tag Manager workspace, with the user's approval before anything is written. Use when the user asks to add a tag, change a trigger, fix a parameter, pause a tag, or add a variable in GTM.
---

# Tag, trigger and variable changes

A change reaches Google in three steps: a draft, the user's approval, the apply. Nothing is written before the apply. The write lands in the workspace. Visitors see it only after a version with it is published, which the `publish-and-rollback` skill covers.

1. Call `gtm_list_containers` and copy the numeric `account_id` and `container_id`. The `GTM-XXXXXXX` public id is rejected as an id. Call `gtm_list_workspaces` for the `workspace_id`. If the container has several workspaces, ask which one.
2. Know the current state. For an edit, call `gtm_get_entity` and start from the entity it returns. For a new tag, call `gtm_get_container_snapshot` to find the trigger ids and variable names it will use, and an existing tag of the same type to copy the shape from.
3. Call `gtm_draft_entity_change` with `entity_type`, the `entity` and a `reasoning` the user will read.
   - An edit takes `entity_id` and replaces the whole entity. Send every field the entity should keep, not only the one that changes. Leave out `path`, the ids, `fingerprint` and `tagManagerUrl`. HYPD records the fingerprint itself.
   - A new entity has no `entity_id`.
   - `parameter` entries have `key` and `type` (`template`, `boolean`, `integer`, `list` or `map`), with `value`, `list` or `map` to match.
   - A custom event trigger holds its event name in `customEventFilter`. Other conditions go in `filter`. A filter in the wrong field can be accepted and ignored.
   - To pause a tag, send it with `paused: true`. There is no delete.
4. Show the user the change. The result has `action` (`create` or `update`), `current` (null on a new entity) and `proposed`. Present the fields that differ side by side, with the reasoning, and ask for a yes.
5. Call `gtm_approve_change_draft` with the `draft_id` and the user's reply, word for word, as `user_confirmation`. Don't write the confirmation for them. HYPD refuses to apply a draft without it. If the user wants something different, send a new draft with `supersedes_draft_id`.
6. Call `gtm_apply_change_draft` with the `draft_id`. Each draft applies once. Check `droppedFields` in the result: it lists fields Google accepted and then discarded. Tell the user about each one, because that part of the change did not happen.

## When a draft is refused

- "Changes are turned off for this container": the container's owner has to turn them on in HYPD. Call `gtm_get_enable_changes_link` and give the user the link. Only they can use it.
- A rate-limit error names the wait in seconds. All HYPD users share one budget for Tag Manager calls.
- A failed apply closes the draft. Read the entity again with `gtm_get_entity` and send a new draft from that state.

## After the apply

Say that the change is in the workspace and not live. Offer the next step: a version and a publish, each with its own approval. Don't suggest that the change can be tested with these tools. Tag Assistant preview does that, in Tag Manager itself.

The change tools are listed on HYPD's paid plans and during the free trial. If they are missing from the tool list, say so and point to the plan. Clients and transformations in a server container can't be changed with these tools.
