---
name: seo-content-keywords
description: Find keywords and topic clusters for SEO content, blog posts and landing pages, with search volume and trends. Use when the user asks what to write about, wants keywords for an article or page, a content plan, or topic clusters for organic search.
---

# Keywords for SEO content

1. Get the topic, the audience, and the country and language. Ask for the market if it's missing.
2. Write 5 to 20 seed keywords covering the topic's main angles: the core term, problems, comparisons and how-to phrasing.
3. Call `keyword_find_ideas` once with all seeds. For more pages or another order, call `get_job_result` with the `job_id` from the answer instead of a new lookup.
4. Group the ideas by search intent:
   - informational ("how to", "what is"): guides and blog posts
   - commercial ("best", "vs", "review"): comparison pages
   - transactional (product and service terms): landing pages
5. Within each group, cluster keywords one page can rank for together, and pick the highest-volume keyword as the page's main target.
6. Use the 12-month trend in the results to mark seasonal topics and when to publish.

## Present

A table of clusters: suggested page, main keyword, supporting keywords, combined monthly volume, intent and seasonality. Order by volume. Be clear that competition and bids in these results measure advertiser demand, not how hard a keyword is to rank for organically. This plugin can't check current rankings or backlinks.
