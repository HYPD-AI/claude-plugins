---
name: server-container-audit
description: Audit a server-side Google Tag Manager container. Lists its clients, transformations, tags and triggers and shows which client feeds which tags. Use when the user asks about server-side tagging, sGTM, a server container, a Conversions API tag, or why server events are missing.
---

# Server container audit

1. Call `gtm_list_containers`. A server container has `usage_context: ["server"]`. Copy its numeric `account_id` and `container_id`. The `GTM-XXXXXXX` public id is rejected as an id.
2. Call `gtm_get_live_version` for what runs now. Besides `version.tag`, `version.trigger` and `version.variable` it has `version.client` and, when the container uses them, `version.transformation`. `version.container.taggingServerUrls` lists the server's addresses. For the workspace, call `gtm_list_workspaces` and `gtm_get_container_snapshot`, where the lists are named `clients` and `transformations`.
3. Read the clients first. A client claims an incoming request and turns it into events. `priority` decides which client gets a request several could claim, higher first. A `gaaw_client` takes GA4 hits. A `gtm_client` serves a web container's script, and its `allowedContainerIds` names which ones. A `cvt_...` client comes from a custom template.
4. Read the triggers. Server triggers usually filter on `{{Client Name}}` and `{{Event Name}}`. A trigger that names a client the container doesn't have never fires.
5. Read the tags by destination. `sgtmgaaw` sends to GA4 and `sgtmadsct` is a Google Ads conversion. `cvt_...` tags come from templates, which `version.customTemplate` lists by name without their code.
6. Check the chain for each conversion: a client that receives the event, a trigger that matches the client and event name, and a tag on that trigger. Then check the web side if the user has that container too: its Google tag needs a `server_container_url` that matches one of `taggingServerUrls`.

## Report

Draw the flow in a table: client, events it produces, trigger, tags fired, destination. Then the gaps: events with no tag, tags on a trigger that can't match, two tags sending the same conversion to one destination.

Server tags often hold API tokens and secrets in their parameters. Don't repeat those values. Say that the parameter is set, and suggest moving a secret out of a plain parameter when it sits in one.

The tools read configuration only. They can't show incoming requests, the server's logs or whether a platform accepted an event. Clients and transformations can be read but not changed with these tools. Tags, triggers and variables can, with the `tag-changes` skill.
