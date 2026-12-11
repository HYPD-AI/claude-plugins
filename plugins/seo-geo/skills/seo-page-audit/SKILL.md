---
name: seo-page-audit
description: Audit one page for on-page SEO, content structure and speed. Use when the user asks for an SEO audit of a URL, a technical SEO check, why a page doesn't rank, title and meta description checks, heading structure, structured data, page speed or Core Web Vitals.
---

# Audit a page

Each call reads one page. HYPD has no site crawler. For a whole site, audit the start page and one page per main template, such as a category, a product and an article page, or the top pages from Search Console.

1. Get the full URL, protocol included.
2. Call `seo_page_audit` with `url`. Read:
   - `status_code`, and `location` when the URL redirects.
   - Under `meta`: `title` with `title_length`, `description` with `description_length`, and `canonical`.
   - `htags` under `meta` for the headings by level. One H1 that states the page's topic is the target.
   - `failed_checks`. `has_micromarkup` in the list means the page has no structured data, `no_image_alt` means images lack alt text.
   - `plain_text_word_count` under `content`, and `onpage_score`.

   The audit returns no HTML, no hreflang and no full redirect chain. Two `seo_page_audit` calls to the same host sent at once fail with "duplicate crawl host", so run them one after another.
3. Call `seo_page_outline` with `url` for the content: each heading with the text under it. `heading_issues` in `summary` lists a missing H1, several H1s and skipped levels. An empty outline on a page that renders in the browser needs `javascript: true`, which costs more.
4. Call `seo_page_lighthouse` with `for_mobile: true`, the audit Google indexes with. `categories` holds scores from 0 to 1, where 0.9 and up passes. `metrics` holds LCP, CLS and TBT with their values, and `failed_audits` the causes with the files behind them. Lighthouse is a lab test from one run. It has no INP and no field data from real visitors.
5. On the user's own site, call `seo_gsc_list_sites`, then `seo_gsc_page_query_breakdown` with `page`. The queries the page gets are the measure for its title and content. Skip this for other people's pages.
6. `seo_page_screenshot` shows the rendered page when layout matters.

## Report

Group findings as blocking (wrong status, wrong canonical, noindex, no H1), important (title or description missing or too long, thin content, failing Core Web Vitals, no structured data) and minor. For each give what the tool returned and the change to make. Name the third-party scripts behind speed problems when `failed_audits` lists them.

The page tools are research lookups and use the user's allowance. The on-page score is a third-party score, not a Google metric.
