---
name: keyword-research
description: Research keywords for organic search with search volume, keyword difficulty, search intent and trends. Use when the user asks for keyword ideas, long-tail keywords, which keywords to target, how hard a keyword is to rank for, or whether a topic is seasonal or growing.
---

# Research keywords for SEO

1. Get the topic and the market. Every keyword tool needs `country` and `language` by name, such as "United States" and "English". Ask when they're missing. The tools don't infer a market.
2. Collect candidates:
   - `seo_keyword_ideas` with 1 to 20 seed `keywords` covers the breadth of a topic. `get_job_result` with the `job_id` returns further pages, and `sort_by: "search_volume"` there puts the largest first.
   - `seo_keyword_suggestions` with one `keyword` returns longer searches that contain it. `max_difficulty`, `min_volume` and `exclude_words` filter the rows.
   - `seo_related_keywords` with one `keyword` returns adjacent terms. `max_keywords` up to 9 returns only the closest searches.
3. Call `seo_keyword_overview` with the shortlist. Each row has `search_volume`, `keyword_difficulty` from 0 to 100, `intent` with `secondary_intents`, `yearly_trend_percent` and `serp_features`. `ai_overview` among the features means Google answers the search itself, which lowers clicks. Keywords without data are listed in `skipped_keywords`.
4. For a longer list that only needs sizes, use `seo_keyword_search_volume`.
5. Call `seo_google_trends` with up to 5 terms and `time_range: "past_5_years"`. Add `country`, or the numbers are worldwide. `keywords` gives each term's average, peak and latest value. Read growth and season from the `interest` series. The period in `unfinished_point` isn't over yet, so leave it out of the comparison. Values are relative interest from 0 to 100 within one call, not volume.
6. For the best candidates, the `serp-analysis` skill shows who ranks today.

## Present

A table: keyword, monthly volume, difficulty, intent, trend, and whether an AI Overview shows. Group by intent: informational terms for guides, commercial terms such as "best" and "vs" for comparison pages, transactional terms for product and landing pages. Recommend the keywords with enough volume and a difficulty the site can reach, and say why.

Every figure is a third-party estimate. `competition` and the bid columns in `seo_keyword_ideas` and `seo_keyword_search_volume` measure advertiser demand, not how hard a keyword is to rank for. `keyword_difficulty` is the organic measure. Each new lookup uses the user's research allowance.
