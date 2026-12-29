---
name: hypd-get-started
description: Help someone new to Keyword Research by HYPD AI run a first keyword search. Use when the user has just installed the plugin, asks how to get started, or asks what it can do. A concrete keyword question goes straight to the research-keywords skill instead.
---

# Get started with Keyword Research by HYPD AI

Keyword Research by HYPD AI finds keyword ideas, search volumes, CPCs, competition and ad traffic forecasts for a country and language. No ad account is needed to start. With Google Ads connected in HYPD, ideas, volumes and forecasts come from Google Keyword Planner where available, instead of third-party market data.

## Show the steps

Call `hypd_show_getting_started`. It returns the user's own steps: a first keyword search, then connecting Google Ads for Google's own numbers. Finished steps come back marked done.

- Where Claude renders MCP Apps, the steps appear as a widget with a button each. Say in one sentence that the steps are shown above, and let the user click.
- Elsewhere, list the steps with their links and prompts.
- If the HYPD connector isn't connected yet, tell the user to connect it from this plugin's **Connectors** tab and sign in with their HYPD account.
- If the tool isn't available, ask for one or two seed keywords and a target country, then follow the research-keywords skill.

## When the user already knows what they want

If the user names keywords, a market or a budget, use the matching skill instead of showing the steps. Answer questions about HYPD itself (plans, lookup limits, privacy) from `hypd_search_help` and cite the article.
