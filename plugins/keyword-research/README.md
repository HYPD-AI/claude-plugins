# Keyword Research by HYPD AI

Keyword research for paid search and SEO with Claude. Ask for keyword ideas, search volumes, CPCs and competition for any supported country and language, build a keyword plan for a Google Ads campaign, forecast what it would cost, or find topics for SEO content. No ad account is needed to start. With Google Ads connected in HYPD, ideas, volumes and forecasts come from Google Keyword Planner where available.

## What it does

- **Keyword ideas and volumes**: related keywords from up to 20 seeds, and volume, CPC, competition, top-of-page bids and 12-month trends for up to 1,000 keywords at once.
- **Campaign keyword plans**: keywords grouped into ad groups with match types, bids and negatives.
- **Budget forecasts**: total clicks, average CPC and cost for a keyword list at a bid and match type.
- **SEO content keywords**: topic clusters by search intent and seasonality.
- **Market comparison**: demand and click costs across countries and languages.
- **Negative keyword ideas**: related searches with the wrong intent, grouped by reason.

## Use it

In Claude Code: `/plugin install hypd-keyword-research --marketplace HYPD-AI/claude-plugins`. In claude.ai, Cowork or the desktop app, add it from **Plugins**.

1. Install the plugin, then connect **Keyword Research by HYPD AI** from the plugin's **Connectors** tab and sign in with your HYPD account.
2. Ask, for example: "Find keyword ideas for running shoes in the US", "Build a keyword plan for my yoga studio in Berlin" or "What would 'project management software' cost per month at a 3 dollar bid?"
3. Optional: connect Google Ads in HYPD to get Google Keyword Planner data.

## Data

The plugin's skills are instructions only. Lookups run through HYPD's MCP server at `keywordresearch.hypd.ai`, which uses Google Keyword Planner where available when your Google Ads account is connected, and third-party market data otherwise. Lookups count against your HYPD lookup allowance. Paging or re-sorting a result doesn't. HYPD is read-only: it never creates or changes campaigns, bids or budgets. See the [privacy policy](https://www.hypd.ai/privacy).

HYPD AI is an independent product and is not affiliated with or endorsed by Google. Google Ads and Keyword Planner are trademarks of Google LLC.
