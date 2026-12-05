---
name: tag-troubleshooting
description: Find out from the Google Tag Manager configuration why a tag does not fire or sends the wrong values. Follows one tag to its triggers, filters and variables. Use when the user says an event, conversion or pixel is missing, fires twice, fires on the wrong pages, or sends a wrong parameter.
---

# Tag troubleshooting

1. Call `gtm_list_containers` and copy the numeric `account_id` and `container_id`. The `GTM-XXXXXXX` public id is rejected as an id. Then `gtm_list_workspaces` for the `workspace_id`.
2. Call `gtm_get_container_snapshot` and find the tag by name, type or the event it sends. If no tag matches, say so: the event may come from code on the site, which these tools can't read.
3. Check whether the change is live. Call `gtm_get_live_version` and look for the same tag in `version.tag`. A tag that exists in the workspace and not in the live version was never published. This is a common cause.
4. Read the tag in full with `gtm_get_entity` (`entity_type: "tag"`), then each trigger in `firingTriggerId` and `blockingTriggerId` (`entity_type: "trigger"`). Check, in this order:
   - `paused: true` on the tag.
   - A blocking trigger that matches the same pages or events as the firing trigger.
   - The trigger's conditions. A custom event trigger holds the event name in `customEventFilter`, compared with `{{_event}}`. It must match the name the site pushes to the data layer, letter for letter. Further conditions sit in `filter`.
   - `tagFiringOption`. `oncePerEvent` fires once for each matching event, `oncePerLoad` only once per page.
   - A `setupTag` that must run first.
5. For a wrong value, follow the parameter to its variable. `{{Variable name}}` in a tag's `parameter` points to a row in `variables`. Read it with `gtm_get_entity` (`entity_type: "variable"`). A data layer variable (type `v`) names its key in the `name` parameter, and that key must match what the site pushes.
6. For a tag that fires twice, look for two tags sending the same event, or one tag with two firing triggers that both match.

## Report

Name the cause you found in the configuration, with the entity's name and id and the field that shows it. If the configuration looks right, say so plainly and list what is left to check outside Tag Manager: whether the site pushes the event, with which name and keys, and whether consent blocks the tag. Tag Assistant preview shows that, and these tools can't run it.

To fix the configuration, use the `tag-changes` skill. A fix reaches visitors only after a version with it is published.
