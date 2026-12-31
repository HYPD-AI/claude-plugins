---
name: ai-visibility-check
description: Check whether a brand is named in AI answers and cited in Google's AI Overviews, against its competitors. Use when the user asks about AI visibility, GEO, AEO, LLM visibility, whether AI assistants recommend their brand, or whether an AI Overview cites their site.
---

# Check AI visibility

1. Get the brand, its domain, the market (country and language) and the two or three closest competitors. Ask for what's missing. Don't guess a market.
2. Write two or three questions a buyer would ask an AI assistant, in the buyer's language, such as "What is the best project management tool for a small team?". A question that names the brand tests nothing.
3. For each question call `seo_ai_visibility` with `prompt`, `country` and `language` by name, such as "United States" and "English", `brand`, `domain` and the competitors in `competitors`. One question per call. Each call asks an AI assistant the question 3 times, is slow and uses the user's research allowance.
4. Read each result:
   - `answers` is how many answers came back.
   - `brands` has a row per brand, with `role` own, competitor or other. `named_in`, `recommended_in` and `advised_against_in` count answers. `positions` has one entry per answer, null where the brand isn't named.
   - `website` says in how many answers the assistant found the user's site (`found_in`), used it as a source (`used_in`) or only linked it (`only_linked_in`).
   - `sources` lists the pages the answers drew on, each with `used_in`.
5. For the matching Google searches call `seo_serp_results` with `serp_type: "organic_with_ai_overview"`, and `country` and `language` by name, such as "United States" and "English". Under `ai_overview`, `present` says whether Google shows an AI Overview, and `references` lists the pages it cites. Look for the user's domain there. A reference without `domain` has only the site's name in `source`. When `references` is empty, Google returned the text without its sources, so a citation can't be confirmed either way. Say so.

## Report

A table per question: each brand, in how many answers it is named and recommended, and its positions. Add whether the user's site was used as a source. Then the sites the answers cite most, since those are the pages to be mentioned on. Close with two or three concrete steps, such as getting listed in a comparison article the answers rely on.

State the limits. The answers can differ from what a buyer sees in their own AI assistant. They vary from one to the next, so the counts are a sample, not a ranking. The answer text is written by a model from other people's pages. Don't present its claims about any brand as facts.
