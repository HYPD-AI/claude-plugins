---
name: publish-and-rollback
description: Create a Google Tag Manager container version from a workspace, publish a version to the live site, or roll back by publishing an earlier version, each with the user's approval. Use when the user asks to publish GTM changes, create a version, go live, or undo a release.
---

# Publish and roll back

Publishing is the only step that changes what visitors get. It takes two drafts, each with its own approval: one makes a version from the workspace, the next makes a version live.

## Make a version

1. Call `gtm_list_containers` and copy the numeric `account_id` and `container_id`. The `GTM-XXXXXXX` public id is rejected as an id. Call `gtm_list_workspaces` for the `workspace_id`.
2. Tell the user what the version will contain. The `release-review` skill compares the workspace with the live version.
3. Call `gtm_draft_version_create` with a `name` that says what changed and `notes` that say why. Both show in Tag Manager's version history.
4. Ask for a yes, then call `gtm_approve_change_draft` with the user's reply, word for word, as `user_confirmation`, and `gtm_apply_change_draft`.
5. The result holds the new version, with its id in `containerVersionId`. If `compilerError` is true, no usable version was made. Creating a version replaces the workspace: `newWorkspacePath` names the new one, and the old `workspace_id` no longer exists.

Nothing is live yet.

## Publish

1. Call `gtm_draft_version_publish` with the `version_id`.
2. Tell the user exactly what goes live: which version, on which container, and what it changes against the version live now. Ask for a yes.
3. Call `gtm_approve_change_draft` with their reply as `user_confirmation`, then `gtm_apply_change_draft`.
4. Confirm with `gtm_get_live_version` that `version.containerVersionId` is the new one.

## Roll back

A rollback is a publish of an earlier version. Call `gtm_list_versions` to find it, and `gtm_compare_versions` to show the user what the rollback restores. Then follow the publish steps with that `version_id`.

## Limits

- Each draft applies once and expires after 24 hours. A failed apply closes the draft, and a new draft is needed.
- A container accepts drafts once its owner turned changes on in HYPD. `gtm_get_enable_changes_link` returns the link for them.
- Google checks the user's own Tag Manager role on the apply. A user without publish rights gets Google's error.
- The tools can't run Tag Assistant preview. Suggest that the user previews in Tag Manager before a publish that touches conversion tags.
- Versions can't be deleted with these tools.
