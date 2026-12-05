# GTM Audits by HYPD for Google Tag Manager

Audit and change your Google Tag Manager containers in plain language with Claude. Connect a container, then ask for an audit, why an event doesn't fire, whether conversion tracking is set up, what the last release changed, or for a new tag.

## What it does

- **Container audits**: every tag, trigger and variable in a workspace, with paused tags, tags without a firing trigger and unused triggers or variables.
- **Tag troubleshooting**: follows one tag to its triggers, filters and variables to find why it doesn't fire or sends a wrong value.
- **Conversion tracking checks**: which GA4, Google Ads and other platform tags are live, what fires them and which values they send.
- **Release reviews**: what changed between two versions, and what is unpublished in a workspace.
- **Server container audits**: clients, transformations and server tags, and which client feeds which tag.
- **Tag changes**: create or edit a tag, trigger or variable. Claude shows the current and the proposed state, and writes only after you approve.
- **Publish and roll back**: make a version, publish it, or publish an earlier version again, each with your approval.

## Use it

In Claude Code: `/plugin marketplace add HYPD-AI/claude-plugins`, then `/plugin install hypd-google-tag-manager@hypd`. In claude.ai, Cowork or the desktop app, add it from **Plugins**.

1. Install the plugin, then connect **HYPD for Google Tag Manager** from the plugin's **Connectors** tab and sign in with your HYPD account.
2. Connect Tag Manager in HYPD and select the containers Claude may see.
3. Ask, for example: "Audit my GTM container", "Why doesn't my purchase event fire?" or "What changed between the last two published versions?"

## Changes

Every container starts read-only. Its owner turns changes on per container in the HYPD app. A change goes through three steps: Claude drafts it, you approve it in chat, and only then does HYPD write it to Google. Edits land in the workspace, and visitors see them once you approve the publish of a version. HYPD never deletes tags, triggers, variables or versions.

## Data

The plugin's skills are instructions only. Your Tag Manager data is read and written through HYPD's MCP server at `tagmanager.hypd.ai`, using the access you grant when you connect. The tools read configuration: they can't run Tag Assistant preview or tell whether a tag fired on a real page view. See the [privacy policy](https://www.hypd.ai/privacy).

HYPD AI is an independent product and is not affiliated with or endorsed by Google. Google Tag Manager is a trademark of Google LLC.
