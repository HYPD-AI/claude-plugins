---
name: conversion-tracking-check
description: Review the conversion tracking set up in a Google Tag Manager container. Shows which GA4, Google Ads and other platform tags exist, what fires them and which values they send. Use when the user asks whether conversion tracking, a purchase or lead event, the Google tag, or a pixel is set up correctly.
---

# Conversion tracking check

1. Call `gtm_list_containers` and copy the numeric `account_id` and `container_id`. The `GTM-XXXXXXX` public id is rejected as an id.
2. Call `gtm_get_live_version`. It is what visitors get, so it is the right base for this check. Tags are in `version.tag`, triggers in `version.trigger`, variables in `version.variable`. If `live` is false, nothing is published and no tag runs.
3. Group the tags by platform from `type` and `name`:
   - `googtag` is the Google tag. Its `tagId` parameter holds the GA4 measurement id (`G-...`) or another Google tag id. A `server_container_url` row in `configSettingsTable` means hits go to a server container first.
   - `gaawe` is a GA4 event tag. `eventName` holds the event, `eventSettingsTable` its parameters, `measurementIdOverride` the stream it sends to.
   - `html` is custom HTML. Pixels from other platforms often live here. Read the script to see which one.
   - `cvt_...` is a tag from a custom template. `version.customTemplate` lists the templates by name, without their code.
   - For any other type, go by the tag's name and parameters and say that you did.
4. For each conversion tag, resolve its firing trigger and the variables its parameters use. Check:
   - The base tag of the platform fires on all pages, or at least before the conversion tag. Trigger id `2147479553` is All Pages and `2147479573` is Initialization.
   - The conversion tag fires on one specific event or page, not on every page.
   - Value, currency and ids come from variables, not fixed text, unless a fixed value is intended.
   - The same event is not sent by two tags to the same destination.
5. Compare with the workspace when the user has changes in progress: `gtm_list_workspaces`, then `gtm_get_container_snapshot`.

## Report

One table: platform, tag, event or conversion it sends, firing trigger, values sent. Then the gaps, most serious first.

Be clear about the limit. This check reads the configuration. It can't confirm that an event reaches GA4 or Google Ads, that the site pushes the data layer event, or that the numbers match. Those need Tag Assistant preview and the platform's own reports. Tag parameters can hold API keys and tokens. Don't repeat such values in the report.

For a server container, use the `server-container-audit` skill. To add or fix a tag, use `tag-changes`.
