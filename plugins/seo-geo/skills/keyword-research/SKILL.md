---
name: keyword-research
description: Research keywords for organic search with search volume, keyword difficulty, search intent and trends. Use when the user asks for keyword ideas, long-tail keywords, which keywords to target, how hard a keyword is to rank for, or whether a topic is seasonal or growing.
---

# Research keywords for SEO

1. Get the topic and the market. Every keyword tool needs `country` and `language` by name, such as "United States" and "English". Ask when they're missing. The tools don't infer a market.
2. Collect candidates:
   - `seo_keyword_ideas` with 1 to 20 seed `keywords` covers the breadth of a topic. `sort_by: "search_volume"` puts the largest first. A lookup can hold 1,000 rows, so page with `result_id` instead of asking again.
   - `seo_keyword_suggestions` with one `keyword` returns longer searches that contain it. `max_difficulty` and `min_volume` filter the rows.
   - `seo_related_keywords` with one `keyword` returns adjacent terms. `depth: 2` goes one step further, about 70 terms.
3. Call `seo_keyword_overview` with a shortlist of up to 100. Each row has `search_volume`, `keyword_difficulty` from 0 to 100, `intent` with `secondary_intents`, `yearly_trend_percent` and `serp_features`. `ai_overview` among the features means Google answers the search itself, which lowers clicks. Keywords without data are left out of the rows.
4. For a longer list that only needs sizes, `seo_keyword_search_volume` takes up to 1,000 keywords.
5. Call `seo_google_trends` with up to 5 terms and `time_range: "past_5_years"`. In `summary`, `keywords` gives each term's direction and, under `seasonality`, its `peak_months`. Values are relative interest from 0 to 100 within one call, not volume.
6. For the best candidates, the `serp-analysis` skill shows who ranks today.

## Present

A table: keyword, monthly volume, difficulty, intent, trend, and whether an AI Overview shows. Group by intent: informational terms for guides, commercial terms such as "best" and "vs" for comparison pages, transactional terms for product and landing pages. Recommend the keywords with enough volume and a difficulty the site can reach, and say why.

Every figure is a third-party estimate. `competition` and the bid columns in `seo_keyword_ideas` and `seo_keyword_search_volume` measure advertiser demand, not how hard a keyword is to rank for. `keyword_difficulty` is the organic measure. Results stay readable for 24 hours through `result_id` at no cost, and each new lookup uses the user's research allowance.
