---
name: indexing-check
description: Check why a page isn't on Google or isn't ranking, using Search Console URL inspection. Use when the user asks whether a URL is indexed, why a page doesn't show up in Google, or mentions "crawled - currently not indexed", "discovered - currently not indexed", noindex, canonical, soft 404 or redirect problems.
---

# Check a page's indexing

1. Call `gsc_list_sites` and pick the property the URL belongs to. The URL must sit inside that property.
2. Call `gsc_inspect_url` with the `site_url` and the full `inspection_url`.
3. Read the verdict in this order:
   - **Indexed or not.** If indexed, the problem is ranking, not indexing; check the page's queries with `gsc_page_query_breakdown`.
   - **Google-selected canonical.** If it differs from the URL, Google treats the page as a duplicate of the canonical. Compare the two.
   - **Crawl and fetch state.** Blocked by robots.txt, a server error, a redirect or a soft 404 each stop indexing.
   - **Indexing allowed.** A noindex tag or header keeps the page out on purpose or by mistake.
   - **Coverage state.** "Crawled - currently not indexed" usually points to thin or duplicate content; "Discovered - currently not indexed" to crawl budget or weak internal links.
4. Call `gsc_list_sitemaps` and say whether the URL's sitemap was processed recently and without errors.

## Answer

Say plainly whether the page is indexed, the one or two reasons it isn't, and what to change on the site. HYPD can't request indexing; after a fix, the user requests it in Search Console's URL Inspection tool.
