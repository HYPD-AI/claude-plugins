# SEO & GEO by HYPD: AI Visibility, Keywords, Competitors & Page Audits

Work on SEO and GEO in plain language with Claude. Ask whether AI answers name your brand, why organic traffic dropped, which keywords to target, who ranks for a search, what a competitor ranks for that you don't, or what is wrong with a page.

## What it does

- **AI visibility checks**: whether a brand is named in AI answers and cited in Google's AI Overviews, against its competitors.
- **Organic traffic drops**: sizes a drop in Search Console, finds the pages and queries behind it, and checks indexing, the live results page and GA4.
- **Page audits**: status, title, meta description, canonical, headings, structured data, and Lighthouse speed with Core Web Vitals for one page.
- **Keyword research**: ideas, search volume, keyword difficulty, intent and trends.
- **SERP analysis**: who ranks for a keyword, People Also Ask, featured snippets and the AI Overview.
- **Indexing checks**: Google's verdict for a URL, its canonical, last crawl and the sitemaps.
- **Competitor gaps**: organic competitors, their footprint and the keywords they rank for that you don't.
- **Content briefs**: keyword, intent, questions to answer and the structure of ranking pages.
- **Backlink checks**: link profile, referring domains, lost links and anchor texts, against a competitor.

## Use it

In Claude Code: `/plugin marketplace add HYPD-AI/claude-plugins`, then `/plugin install hypd-seo-geo@hypd`. In claude.ai, Cowork or the desktop app, add it from **Plugins**.

1. Install the plugin, then connect **HYPD for SEO & GEO** from the plugin's **Connectors** tab and sign in with your HYPD account.
2. For your own site's data, connect Google Search Console in HYPD and select a property. GA4 is optional. Research on any site or keyword needs no connection.
3. Ask, for example: "Is my brand named in AI answers for the best CRM for startups in the US?", "Which of my pages lost organic clicks in the last 28 days, and why?" or "Which keywords does my competitor rank for that I don't?"

## Data

The plugin's skills are instructions only. Data is read through HYPD's MCP server at `seo.hypd.ai`, using the access you grant when you connect. HYPD is read-only: it can't change your site, your Search Console property or your GA4 property, and it can't request indexing or submit sitemaps.

Search Console and GA4 figures are your own measured data. Keyword, results-page, competitor and backlink figures are third-party estimates. AI visibility checks send a question to an OpenAI model with web search. Answers vary between runs and can differ from what a user of an AI assistant sees. See the [privacy policy](https://www.hypd.ai/privacy).

HYPD AI is an independent product and is not affiliated with or endorsed by Google or OpenAI. Google Search Console and Google Analytics are trademarks of Google LLC.
