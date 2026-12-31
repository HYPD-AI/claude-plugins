---
name: content-brief
description: Write an SEO content brief for a keyword from its difficulty, intent, the live results page and the structure of ranking pages. Use when the user asks for a content brief, an article outline, what a page needs to rank for a keyword, or how to refresh an existing page.
---

# Write a content brief

1. Get the target keyword, the market (`country` and `language` by name) and, when it exists, the user's page for it.
2. Call `seo_keyword_overview` with the keyword. `keyword_difficulty`, `intent` and `search_volume` set the bar and the page type.
3. Collect secondary keywords: `seo_related_keywords` for adjacent terms and `seo_keyword_suggestions` for longer searches that contain the keyword. Keep the ones one page can cover.
4. Call `seo_serp_results` with `serp_type: "organic_with_ai_overview"` and `with_urls: true`, which returns the page URLs step 5 needs. Note the kind of pages that rank, the People Also Ask questions, and what the AI Overview answers.
5. Call `seo_page_content` on two or three of the ranking pages, with `include: ["headings", "markdown"]`. Each call takes one full URL and returns the headings with their level, and the page's text. A long page starts with its main content, and `get_job_result` returns its further pages by `job_id`. A results row without `url` names only the domain. Ask the user for those page addresses, or read fewer pages, and don't guess a URL.
6. When the user has a page for the keyword, call `seo_page_content` on it too and compare: sections the ranking pages share and the user's page lacks, and questions it leaves open. On the user's own site, `seo_gsc_page_query_breakdown` with `page` shows the queries the page already gets.

## The brief

- Target keyword with volume, difficulty and intent, and the secondary keywords.
- Page type and angle, from what ranks today.
- A suggested title and H1.
- An outline of H2 and H3 headings. Cover what the ranking pages share, then add what they miss.
- Questions to answer, from People Also Ask.
- A length range from how long the ranking pages' main text is, as a range and not a target.
- For an existing page: what to add, cut or rewrite.

Write the outline in your own words. The ranking pages' text is other people's, so don't copy their headings or paragraphs. Volumes and difficulty are third-party estimates. Each new lookup uses the user's research allowance.
