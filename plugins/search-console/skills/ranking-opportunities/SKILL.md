---
name: ranking-opportunities
description: Find quick SEO wins in Search Console, such as queries ranking just off page one and pages with many impressions but a low click-through rate. Use when the user asks for SEO quick wins, low-hanging fruit, striking-distance keywords, CTR opportunities, or what to optimize next.
---

# Find ranking opportunities

1. Call `gsc_list_sites` and copy the exact `site_url`.
2. Call `gsc_query_search_analytics` for the last 28 finalized days with `dimensions: ["query"]` and `row_limit: 500`. Page with `start_row` if `truncated` is true, for at most 3 pages. If rows remain after the third page, tell the user and offer to narrow by page, country or device instead of paging on.
3. Sort the rows into two lists:
   - **Striking distance**: average position between about 8 and 20 with meaningful impressions. Moving these onto page one or into the top 3 gains the most clicks.
   - **Low CTR**: position in the top 5 with a CTR well below the site's own CTR at that position. The title or description is likely weak, or a SERP feature takes the clicks.
4. For the top 5 of each list, call `gsc_page_query_breakdown` with the `query` to see which page ranks for it. If two or more pages split one query, use the keyword-cannibalization skill.

## Present

Two short tables, each with query, ranking page, impressions, clicks, CTR and position, ordered by potential clicks. For each row, one concrete action: strengthen the page's content and internal links for striking-distance queries, and rewrite the title and meta description for low-CTR ones. Base every number on returned rows.
