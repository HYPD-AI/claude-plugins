---
name: hypd-get-started
description: Help someone new to HYPD for Google Search Console connect a property and ask a first question. Use when the user has just installed the plugin, asks how to get started, or has no Search Console property connected yet. A concrete Search Console question goes straight to that task instead.
---

# Get started with HYPD for Google Search Console

HYPD for Google Search Console reads the user's connected Google Search Console properties: clicks, impressions, CTR and average position by query and page, period comparisons, URL index status and sitemaps. It is read-only.

## Show the steps

Call `hypd_show_getting_started`. It returns the user's own steps: connect Search Console and select a property, then ask a first question. Finished steps come back marked done.

- Where Claude renders MCP Apps, the steps appear as a widget with a button each. Say in one sentence that the steps are shown above, and let the user click.
- Elsewhere, list the steps with their links and prompts.
- If the HYPD connector isn't connected yet, tell the user to connect it from this plugin's **Connectors** tab and sign in with their HYPD account.

## When the user already knows what they want

If the user names a task, such as a traffic drop, a page that isn't indexed or a sitemap error, use the matching skill instead of showing the steps. Answer questions about HYPD itself (accounts, plans, privacy) from `hypd_search_help` and cite the article.
