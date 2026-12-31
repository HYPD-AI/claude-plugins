---
name: competitor-gap
description: Find organic search competitors and the keywords they rank for that a site doesn't. Use when the user asks who their SEO competitors are, for a competitor analysis, a keyword gap, what a competitor ranks for, or how their organic footprint compares.
---

# Find the competitor gap

1. Get the user's domain and the market. Domains go bare, without protocol or path. `country` and `language` go by name, such as "United States" and "English". Ask for a missing market.
2. Find the competitors. Take the ones the user names, or call `seo_competitors` with `domain`. Rows have `shared_keywords`, `average_position` and each site's `organic_traffic`. The tool leaves out the largest platforms. Job boards, forums and similar sites can still come back near the top. Leave them out and keep the sites that sell to the same buyers. Confirm the picks with the user when the list is unclear.
3. Call `seo_competitor_domain_overview` with the user's site and the closest competitors in `domains`, one call. Each row in `sites` has `organic_keywords`, `organic_traffic` and `paid_keywords`. A call with one site in `domains` adds the top 3 and top 10 split, the traffic value and keywords gained and lost.
4. For each close competitor call `seo_competitor_keyword_gap` with `domain` and `competitor`. Rows are keywords the competitor ranks for and the user's site doesn't, with `search_volume`, `keyword_difficulty`, `intent`, `position`, `url` and `estimated_traffic`. Put the competitor's brand name in `exclude_words`, since it often fills the first rows. `min_volume` and `max_difficulty` narrow the list, and `mode: "shared"` lists the keywords both rank for with both positions.
5. To see what carries one competitor, call `seo_competitor_ranked_keywords` with `target` and the brand name in `exclude_words`. `max_position: 10` keeps page one. A page URL as `target` narrows it to that page.
6. Call `seo_backlinks_summary` with the user's site and the competitors in `targets`. A much higher `authority` or `referring_domains` on the competitor's side means the gap is link authority as well as content. The `backlink-check` skill goes deeper.

## Report

- A table of the sites: organic keywords, estimated monthly traffic and backlink authority.
- The gap keywords worth going after, grouped by topic, with volume, difficulty and the competitor's ranking page. Leave out brand terms and keywords that don't fit what the user sells.
- Three to five pages to write or improve first, and why.

All of it is third-party estimate. Traffic figures can be far from a site's real numbers, so compare sites with each other and don't quote the figures as measured traffic. For the user's own rankings Search Console is the measured source. Each new lookup uses the user's research allowance.
