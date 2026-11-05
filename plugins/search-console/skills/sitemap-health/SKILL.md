---
name: sitemap-health
description: Check the sitemaps Google knows for a Search Console property, with processing errors, warnings, last download dates and URL counts. Use when the user asks about sitemap errors, whether Google reads their sitemap, or why new pages aren't being discovered.
---

# Check sitemap health

1. Call `gsc_list_sites` and copy the exact `site_url`.
2. Call `gsc_list_sitemaps`.
3. For each sitemap, check:
   - **Errors or warnings**: name them and what usually causes them.
   - **Last downloaded**: more than a few weeks old means Google isn't refetching it; check the sitemap URL loads and is referenced in robots.txt.
   - **URL counts**: a submitted count far above the indexed count points to pages Google chose not to index. Pick two or three sample URLs and use the indexing-check skill on them.
   - **Sitemap index files**: check the child sitemaps too.

## Answer

A short status per sitemap (healthy, warnings or errors), then the fixes in order of impact. HYPD can't submit or resubmit sitemaps; the user does that in Search Console.
