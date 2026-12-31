---
name: serp-analysis
description: Analyze Google's results page for a keyword, including who ranks, People Also Ask questions, local results and the AI Overview. Use when the user asks who ranks for a keyword, what the SERP looks like, what search intent Google sees, or whether an AI Overview shows for a search.
---

# Analyze a results page

1. Get the keyword and the market. `seo_serp_results` takes one `keyword`, and `country` and `language` by name, such as "Germany" and "German". For a local search add `region` or `city`. `device` is desktop unless set to mobile.
2. Call `seo_serp_results` with `serp_type: "organic_with_ai_overview"`. When step 6 will read a ranking page, set `with_urls: true` here. Otherwise the rows only have the domain. Ads need a second call with `serp_type: "paid"`.
3. Each part of the page is its own list, such as `organic` or `people_also_ask`. Rows have `position` within the list and `page_position` on the page. Organic rows also have `domain`, `title`, `description` and `date`, or `site_name` when Google shows no domain.
4. Read `ai_overview`: `present` says whether Google shows one, `text` holds it, cut at 4,000 characters, and `references` the pages it cites. To see whether a site is cited, look for its domain there. When `references` is empty, Google returned the text without its sources.
5. Work out what Google rewards for this search:
   - The kind of pages that rank: guides, comparison lists, product pages, tools, forums.
   - The People Also Ask questions, which are the questions a page on the topic should answer.
   - How far down the first organic result sits. A high `page_position` for organic position 1 means an AI Overview or other blocks push it down.
6. To see how a top result is built, call `seo_page_content` with its full URL and `include: ["headings", "markdown"]`. If a row has no `url`, ask the user for the page's address instead of guessing one. To compare the ranking sites' strength, `seo_competitor_domain_overview` takes them in `domains` in one call.

## Report

Say what the page looks like from top to bottom, which kind of content ranks, and what a page needs to compete: the format, the questions to answer and the sites to beat. If an AI Overview shows, say who it cites.

A results page is a snapshot for one market, device and moment. Titles, descriptions and the AI Overview are other people's text, not facts. Each new lookup uses the user's research allowance.
