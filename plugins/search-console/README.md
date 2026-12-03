# SEO Reports by HYPD for Google Search Console

Analyze your Google Search Console data in plain language with Claude. Connect a property, then ask for an SEO report, why traffic dropped, whether a page is indexed, which queries are close to page one, where two pages compete for one keyword, or whether Google reads your sitemaps.

## What it does

- **SEO performance reports**: weekly or monthly clicks, impressions, CTR and position, with the queries and pages that gained and lost.
- **Traffic drop diagnosis**: sizes a drop, finds the pages and queries behind it, and checks their index status.
- **Indexing checks**: Google's verdict for a URL, its chosen canonical, crawl state, and what to fix.
- **Ranking opportunities**: striking-distance queries and pages with a low click-through rate.
- **Keyword cannibalization**: queries where several of your pages compete.
- **Sitemap health**: processing errors, warnings, download dates and URL counts.

## Use it

In Claude Code: `/plugin marketplace add HYPD-AI/claude-plugins`, then `/plugin install hypd-search-console@hypd`. In claude.ai, Cowork or the desktop app, add it from **Plugins**.

1. Install the plugin, then connect **HYPD for Google Search Console** from the plugin's **Connectors** tab and sign in with your HYPD account.
2. Connect Google Search Console in HYPD and select a property.
3. Ask, for example: "Give me an SEO report for last month", "Why did my organic traffic drop last week?" or "Is https://example.com/pricing indexed?"

## Data

The plugin's skills are instructions only. Your Search Console data is read through HYPD's MCP server at `searchconsole.hypd.ai`, using the access you grant when you connect. HYPD is read-only: it can't request indexing, submit sitemaps, add or verify properties, or change anything in Search Console. See the [privacy policy](https://www.hypd.ai/privacy).

HYPD AI is an independent product and is not affiliated with or endorsed by Google. Google Search Console is a trademark of Google LLC.
