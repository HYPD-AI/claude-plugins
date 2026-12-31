---
name: indexing-check
description: Check whether a page is indexed by Google and why not, using Search Console URL inspection, sitemaps and the live page. Use when the user asks whether a URL is indexed, why a page doesn't show up in Google, or mentions "crawled - currently not indexed", "discovered - currently not indexed", noindex, canonical, soft 404 or sitemap errors.
---

# Check a page's indexing

1. Call `seo_gsc_list_sites` and pick the property the URL belongs to. A URL outside the property is refused. An empty list means Search Console isn't connected. Use the `hypd-get-started` skill.
2. Call `seo_gsc_inspect_url` with `site_url` and the full `inspection_url`. One URL per call.
3. Read `indexStatusResult` in this order:
   - `coverageState`. "Submitted and indexed" means the problem, if any, is ranking. Check the page's queries with `seo_gsc_page_query_breakdown`.
   - `googleCanonical` against `userCanonical`. When they differ, Google treats the page as a duplicate of the one it chose.
   - `robotsTxtState` and `pageFetchState`. A block in the robots file, a server error, a redirect or a soft 404 each stop indexing.
   - `indexingState`. A noindex tag or header keeps the page out, on purpose or by mistake.
   - `lastCrawlTime`. A page Google hasn't crawled for months gets little crawl attention.

   "Crawled - currently not indexed" usually points to thin or duplicate content. "Discovered - currently not indexed" points to weak internal links or crawl budget.
4. Call `seo_gsc_list_sitemaps`. Each sitemap has the time Google last read it, `errors` and `warnings`. HYPD can't read the URLs inside a sitemap, so it can't confirm that one lists the page.
5. When Google's verdict and the user's expectation disagree, call `seo_page_audit` with the URL in `urls`. It shows the live `page_status_code`, `canonical` and whether the page redirects, which is what Google will see on its next crawl. `seo_page_content` with `include: ["meta"]` shows a noindex tag.

## Answer

Say plainly whether the page is indexed, the one or two reasons it isn't, and what to change on the site. For several pages, give a table with URL, coverage state, Google's canonical and the fix.

HYPD can't request indexing. After a fix, the user requests it in Search Console's URL Inspection tool. The `indexed` count inside a sitemap's `contents` can be 0 for a site whose pages are indexed, so don't read it as "nothing indexed".
