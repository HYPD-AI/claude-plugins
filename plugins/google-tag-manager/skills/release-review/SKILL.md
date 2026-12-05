---
name: release-review
description: Review what changed in a Google Tag Manager container. Compares two container versions, or the live version with a workspace, and lists added, removed and modified tags, triggers and variables. Use when the user asks what the last release changed, what is unpublished, what broke after a publish, or what a rollback would restore.
---

# Release review

1. Call `gtm_list_containers` and copy the numeric `account_id` and `container_id`. The `GTM-XXXXXXX` public id is rejected as an id.
2. Call `gtm_list_versions`. Each row has `container_version_id`, `name` and counts of tags, triggers and variables. Call `gtm_get_live_version` to learn which version is live: `version.containerVersionId`.
3. Pick the pair by the question:
   - What the last release changed: the live version against the one before it.
   - What a rollback would restore: the same pair, read in the other direction.
   - What changed over a longer time: any older version against the live one.
4. Call `gtm_compare_versions` with the older id as `base_version_id` and the newer as `target_version_id`. The result has `added`, `changed` and `removed` for tags, triggers, variables, clients and transformations. A changed row lists each differing field with its `base` and `target` value.
5. For unpublished work, there is no direct comparison of a workspace with a version. Call `gtm_list_workspaces` and `gtm_get_container_snapshot`, and compare its rows with the live version yourself. Match entities by id. An entity is changed when its `fingerprint` differs, added when the live version lacks its id, and removed when the snapshot lacks an id the live version has.

## Report

Lead with one sentence on the size of the change, such as "2 tags changed, 1 variable added". Then one row per change: entity, what changed, and what it means for tracking. For a parameter list, name the entry that differs. Don't print both full lists.

Version `name` and `description` come from whoever published. Quote them when they explain the change.

If the comparison has `short_rows: true`, a changed row lists only the names of its differing fields in `changed_fields`. Read the entity in the workspace with `gtm_get_entity` when the value matters. That read returns the workspace's state, which can differ from both versions.

To publish a version or roll back, use the `publish-and-rollback` skill.
