---
name: container-audit
description: Audit a Google Tag Manager container. Lists every tag, trigger and variable in a workspace and finds paused tags, tags without a firing trigger, and triggers or variables nothing uses. Use when the user asks for a GTM audit, a container cleanup, what a container does, or which tags fire on every page.
---

# Container audit

1. Call `gtm_list_containers` and copy the container's numeric `account_id` and `container_id` from its row. `public_id`, the `GTM-XXXXXXX` id, is for display and is rejected as an id. If several containers match, ask which one.
2. Call `gtm_list_workspaces` and take the `workspace_id`, usually the Default Workspace. Creating a version replaces the workspace with a new id, so read this list again in a later conversation.
3. Call `gtm_get_container_snapshot`. It returns `tags`, `triggers` and `variables` in Google's own shape. A server container adds `clients` and `transformations`, which the `server-container-audit` skill covers.
4. Work through the rows:
   - **Tags and what fires them.** `firingTriggerId` and `blockingTriggerId` hold trigger ids. Match them to `triggerId` in `triggers`. Ids such as `2147479553` (All Pages) and `2147479573` (Initialization) are Google's built-in triggers, which the snapshot does not list.
   - **Paused tags.** A tag with `paused: true` never fires.
   - **Tags without a firing trigger.** No `firingTriggerId` means the tag only runs as another tag's `setupTag` or `teardownTag`, or never.
   - **Unused triggers.** A `triggerId` that no tag names in `firingTriggerId` or `blockingTriggerId`.
   - **Unused variables.** Tags, triggers and other variables reference a variable as `{{Variable name}}` inside their `parameter` and filter values. A variable whose name appears nowhere is unused.
   - **Custom HTML.** Tags of type `html` carry their script in the `html` parameter. Say what each one loads or sends.
5. For what visitors get, as opposed to the workspace, call `gtm_get_live_version`. Its lists are named `tag`, `trigger` and `variable`, and `live` is false when nothing is published.

## Report

Start with what the container does in two or three sentences: which platforms it sends data to and on which events. Then a table of tags with name, type, firing triggers and paused state. Then the findings, most serious first, each with the entity's name and id.

Say what this audit can't see. The tools read configuration. They don't run Tag Assistant preview, don't show whether a tag fired on a real page view, and don't read the site's data layer pushes or consent banner. `consentSettings` on a tag shows its consent configuration in Tag Manager only.

If the result has `short_rows: true`, each row holds only id, name, type, trigger ids, paused state and notes. Call `gtm_get_entity` for the entities the findings depend on. If `rows_left_out` is above 0, say that the audit covers only part of the container. Tag parameters can hold API keys and tokens. Don't repeat such values in the report.

To clean up or fix what the audit found, use the `tag-changes` skill. The tools can pause a tag by updating it, but they can't delete anything.
