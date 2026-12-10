---
name: ai-visibility-check
description: Check whether a brand is named in AI answers and cited in Google's AI Overviews, against its competitors. Use when the user asks about AI visibility, GEO, AEO, LLM visibility, whether AI assistants recommend their brand, or whether an AI Overview cites their site.
---

# Check AI visibility

1. Get the brand, its domain, the market (country and language) and the two or three closest competitors. Ask for what's missing. Don't guess a market.
2. Write two or three questions a buyer would ask an AI assistant, in the buyer's language, such as "What is the best project management tool for a small team?". A question that names the brand tests nothing.
3. For each question call `seo_ai_visibility` with `prompt`, `country` as a two-letter code such as "US", `brand`, `domain` and the competitors in `brands`. One question per call, at most 6 calls a minute. Each call is slow and uses the user's research allowance.
4. Read each result:
   - `your_brand.mentioned` and `your_brand.position` say whether the answer names the brand and in which order among the brands checked.
   - `your_brand.domain_cited` says whether one of the cited pages is on the brand's site.
   - `brands` has the same for each competitor.
   - `summary.cited_domains` lists the sites the answer drew on.
5. For the matching Google searches call `seo_serp_results` with `item_types: ["ai_overview"]`, `cited_domain` set to the domain, and `country` and `language` by name, such as "United States" and "English". `ai_overview.present` says whether Google shows an AI Overview, and `ai_overview.cites_domain` whether the site is among its sources. `cites_domain` is left out when no source matches and some sources in `ai_overview.references` have no `domain`. Each source still has its `source` name and `title`, so compare those with the brand, and report the result as unconfirmed. When `ai_overview.references` is empty, Google returned the text without its sources, and `cites_domain` can't confirm either way. Say so.
6. To see how stable a mention is, repeat a question with `runs: 3`. The summary then counts mentions and citations across the runs.

## Report

A table per question: each brand, named or not, its position, and whether its site was cited. Then the sites the answers cite most, since those are the pages to be mentioned on. Close with two or three concrete steps, such as getting listed in a comparison article the answers rely on.

State the limits. The answer comes from an OpenAI model with web search and can differ from what a user of an AI assistant sees. Answers vary between runs, so one run is a sample, not a ranking. The answer text is written by a model from other people's pages. Don't present its claims about any brand as facts.
