---
name: hypd-get-started
description: Help someone new to HYPD for Google Tag Manager connect a container and ask a first question. Use when the user has just installed the plugin, asks how to get started, or has no Tag Manager container connected yet. A concrete Tag Manager question goes straight to that task instead.
---

# Get started with HYPD for Google Tag Manager

HYPD for Google Tag Manager reads the user's connected containers: workspaces, tags, triggers, variables, versions and what is live. It can also create and edit tags, triggers and variables and publish versions, each after the user's approval. It never deletes anything.

## Show the steps

Call `hypd_show_getting_started`. It returns the user's own steps: connect Tag Manager and select containers, then run a first audit. Finished steps come back marked done.

- Where Claude renders MCP Apps, the steps appear as a widget with a button each. Say in one sentence that the steps are shown above, and let the user click.
- Elsewhere, list the steps with their links and prompts.
- If the HYPD connector isn't connected yet, tell the user to connect it from this plugin's **Connectors** tab and sign in with their HYPD account.

## Reading and changing

Every container starts read-only. To let Claude draft changes for a container, its owner turns them on in the HYPD app. `gtm_get_enable_changes_link` returns the link for one container. Give it to the user. Only they can use it.

## When the user already knows what they want

If the user names a task, such as an audit, a missing event or a new tag, use the matching skill instead of showing the steps. Answer questions about HYPD itself (accounts, plans, privacy) from `hypd_search_help` and cite the article.
