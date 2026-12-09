---
name: hypd-get-started
description: Help someone new to HYPD for SEO & GEO connect Search Console and ask a first question. Use when the user has just installed the plugin, asks how to get started or what it can do, or has no Search Console property connected yet. A concrete SEO question goes straight to that task instead.
---

# Get started with HYPD for SEO & GEO

HYPD for SEO & GEO shows how a site is found in Google's organic results, in Google's AI Overviews and in AI answers. It reads the user's own Search Console, and GA4 when connected, and researches any site or keyword: keywords, results pages, AI answers, competitors, backlinks and pages. It is read-only.

The research tools work before anything is connected. Search Console and GA4 are only needed for questions about the user's own site.

## Show the steps

Call `hypd_show_getting_started`. The steps are: connect Search Console and select a property, a first question about organic clicks, and a question about whether AI answers name the user's brand.

- Where Claude renders MCP Apps, the steps appear as a widget with a button each. Say in one sentence that the steps are shown above, and let the user click.
- Elsewhere the result holds only `done_count` and `step_count`. Name the three steps yourself. `seo_gsc_list_sites` shows whether the first one is done: an empty list means Search Console isn't connected in HYPD or no property is selected.
- If the HYPD connector isn't connected yet, tell the user to connect it from this plugin's **Connectors** tab and sign in with their HYPD account.

## When the user already knows what they want

If the user names a task, use the matching skill instead of showing the steps:

- AI answers and AI Overviews: `ai-visibility-check`
- Lost organic traffic: `organic-traffic-drop`
- One page's SEO and speed: `seo-page-audit`
- Keywords: `keyword-research`
- A results page: `serp-analysis`
- A page missing from Google: `indexing-check`
- Competitors: `competitor-gap`
- A new or refreshed page: `content-brief`
- Links: `backlink-check`

Answer questions about HYPD itself (accounts, plans, privacy) from `hypd_search_help` and cite the article.
