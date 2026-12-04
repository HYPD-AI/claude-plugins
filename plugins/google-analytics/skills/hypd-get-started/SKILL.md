---
name: hypd-get-started
description: Help someone new to HYPD for Google Analytics connect a GA4 property and ask a first question. Use when the user has just installed the plugin, asks how to get started, or has no Google Analytics property connected yet. A concrete analytics question goes straight to that task instead.
---

# Get started with HYPD for Google Analytics

HYPD for Google Analytics reads the user's connected GA4 properties: traffic, engagement, conversions and revenue by channel, campaign and landing page, e-commerce products, funnels and realtime activity. It is read-only.

## Show the steps

Call `hypd_show_getting_started`. It returns the user's own steps: connect Google Analytics and select properties, then ask a first question. Finished steps come back marked done.

- Where Claude renders MCP Apps, the steps appear as a widget with a button each. Say in one sentence that the steps are shown above, and let the user click.
- Elsewhere, list the steps with their links and prompts.
- If the HYPD connector isn't connected yet, tell the user to connect it from this plugin's **Connectors** tab and sign in with their HYPD account.

## When the user already knows what they want

If the user names a task, such as a traffic report, a drop in conversions or a checkout funnel, use the matching skill instead of showing the steps. Answer questions about HYPD itself (accounts, plans, privacy) from `hypd_search_help` and cite the article.
