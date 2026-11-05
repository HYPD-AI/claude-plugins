---
name: keyword-cannibalization
description: Detect keyword cannibalization in Search Console, where several pages of one site compete for the same query. Use when the user asks about cannibalization, duplicate rankings, two pages ranking for one keyword, or rankings that keep switching between pages.
---

# Check keyword cannibalization

1. Call `gsc_list_sites` and copy the exact `site_url`.
2. Pick the queries to check. If the user named some, use those. Otherwise call `gsc_query_search_analytics` for the last 28 finalized days with `dimensions: ["query"]` and take the top queries by impressions.
3. For each query, call `gsc_page_query_breakdown` with that `query`. It returns the pages that got impressions for it.
4. Flag a query when two or more pages each get a real share of its impressions or clicks, and neither clearly dominates. Calls run one at a time; stop at about 20 queries and tell the user if more remain.

## Report

For each flagged query: the competing pages with impressions, clicks and average position each, and a recommendation:
- merge the weaker page into the stronger one and redirect it,
- or differentiate the pages so each targets its own intent,
- or point internal links and the canonical at the page that should rank.

One page ranking for many queries is normal and isn't cannibalization.
