---
name: serp-analysis
description: Analyze Google's results page for a keyword, including who ranks, People Also Ask questions, featured snippets, local results and the AI Overview. Use when the user asks who ranks for a keyword, what the SERP looks like, what search intent Google sees, or whether an AI Overview shows for a search.
---

# Analyze a results page

1. Get the keyword and the market. `seo_serp_results` takes one `keyword`, and `country` and `language` by name, such as "Germany" and "German". For a local search add `region` or `city`. `device` is desktop unless set to mobile.
2. Call `seo_serp_results` with the blocks to read in `item_types`. Only those come back. A useful default is `["organic", "people_also_ask", "featured_snippet", "ai_overview"]`. Add `"local_pack"` for local searches, `"paid"` for ads, `"video"` or `"shopping"` when the search suggests them.
3. Read the rows in page order. Each has `type`, `position` within its type, `page_position` on the page, `title` and `domain`, and `url`, `description` and `date` when the result carries them. A row without `domain` carries `site_name`, the site's name as Google shows it, such as "Reddit · r/projectmanagement". `page_size` is 10 by default and at most 50, and `result_id` pages through the rest at no cost.
4. Read `ai_overview`: `present` says whether Google shows one, `text` holds it, cut at 4,000 characters, and `references` the pages it cites. Each reference has `source`, the site's name as Google shows it, and `title`, and `domain` when it is known. With `cited_domain` set, `cites_domain` is true when a reference's domain matches and false when every reference has a domain and none matches. It is left out when none matches and some references have no domain, so the answer is unknown, not no. When `references` is empty, Google returned the text without its sources.
5. Work out what Google rewards for this search:
   - The kind of pages that rank: guides, comparison lists, product pages, tools, forums.
   - The People Also Ask questions, which are the questions a page on the topic should answer.
   - How far down the first organic result sits. A high `page_position` for organic position 1 means an AI Overview or other blocks push it down.
6. To see how a top result is built, call `seo_page_outline` with its full URL. A row without `url` names only the domain, so ask the user for the page's address instead of guessing one. To compare the ranking sites' strength, `seo_competitor_domain_overview` takes them in `domains` in one call.

## Report

Say what the page looks like from top to bottom, which kind of content ranks, and what a page needs to compete: the format, the questions to answer and the sites to beat. If an AI Overview shows, say who it cites.

A results page is a snapshot for one market, device and moment. Titles, descriptions and the AI Overview are other people's text, not facts. Each new lookup uses the user's research allowance.
