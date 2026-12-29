---
name: research-keywords
description: Research keyword ideas, compare search demand and forecast advertising traffic using HYPD Keyword Research. Use for keyword market research and advertising planning, not campaign changes, live Account reporting or organic rank tracking.
---

# HYPD Keyword Research

Use the plugin's Keyword Research MCP for market estimates. The user's explicit instructions take precedence over these workflow guidelines. Choose only the steps needed for their request; the ideas → volumes → forecast sequence is a useful workflow, not a prerequisite for every query.

## Choose the tool

- `keyword_find_ideas`: expand 1–20 seed `keywords` into related ideas with available search volume, competition and top-of-page bids.
- `keyword_search_volume`: look up volume, CPC, competition, bid ranges and available 12-month trends for an existing list. Batch up to 1,000 `keywords` per call rather than calling once per keyword.
- `keyword_ad_forecast`: estimate total clicks, average CPC and cost for up to 1,000 `keywords` together. To compare keywords or groups, forecast each in its own call. A forecast requires a positive `max_cpc` in USD and `match_type` (`exact`, `phrase` or `broad`). `forecast_window` accepts `next_week`, `next_month` or `next_quarter` and defaults to `next_month`. If the user has several Google Ads accounts and the call names none, the answer may list them. Ask which one to use and pass its ID as `google_ads_id`.
- `keyword_locations_and_languages`: list the countries and languages with data. This static reference does not count toward lookup limits.
- `get_job_result`: get a result that was still `pending`, further pages, or another order, by the `job_id` from an earlier answer.

A HYPD sign-in is required. A Google Ads Connection is not required: all lookups use Google Keyword Planner where available when the user has a usable Google Ads Account, and third-party market data otherwise. The answer's `searched.source` says which. Let the server choose the provider. Availability depends on Account permissions and data coverage. If tools are unavailable, explain that the plugin's MCP must be enabled and authenticated before retrieving estimates.

## Establish the research inputs

Research calls require `country` and `language` by their English names. For local data, add `region` or `city`. Other spellings of a listed name are matched to it. Use the market already specified in the conversation; ask when it is missing or ambiguous rather than silently choosing a default. Check the reference when unsure whether a market is covered. Derive seed keywords from a product or topic if appropriate; the tools do not accept URL seeds. A forecast also needs the user's intended bid and match type, or an explicitly agreed hypothetical scenario.

Go directly to metrics when the user supplies a keyword list. Find ideas when they need a shortlist. Add a forecast when they ask about advertising traffic or budget. Do not fetch all three stages automatically. If a list exceeds a tool's limit, narrow or split it according to the requested scope, explaining that each batch is a separate lookup.

## Reuse returned results

Idea and volume answers hold the rows in `keywords`, the market and source in `searched`, and `page`, `page_size`, `total_pages`, `total_rows` and `sortable_by` in `paging`. The first page has up to 100 rows in the data source's order.

For another page or order, call `get_job_result` with the `job_id` from the answer and the needed `page`, `page_size`, `sort_by` and `sort_order`. For example: `job_id`, `sort_by: "search_volume"`, `page_size: 10`. `sort_by` takes `search_volume`, `competition_index`, `low_top_of_page_bid` or `high_top_of_page_bid`. Keep the same `page_size` and order across pages. A forecast has one row, so it has no pages and can't be sorted.

These reads don't use another lookup. Use an actual `job_id` rather than a placeholder. If the ID is not found, explain that a new lookup is needed; if the user specifically asked to avoid one, stop at that limitation.

## Present the result and its limits

Present the returned metrics that answer the request, usually in a compact table. Preserve missing values, currencies and units; do not reinterpret a missing metric as zero. Forecast bids and monetary metrics use USD regardless of Account currency. Retain currency supplied with other results, and do not claim one if none is given. Distinguish keyword competition and bid estimates from organic SEO difficulty.

Identify the country, language and forecast window where applicable. State when only a page of a larger result is shown. For a result read again by `job_id`, explain that it is the earlier data, not a refresh. Separate returned metrics from your own clustering, prioritization or interpretation. Do not promise traffic, rankings, conversions or ROAS from these estimates.

Lookups count toward the user's lookup limits. The reference list and `get_job_result` do not. Relay returned usage notices and limit errors as given, including any reset time they state. The packaged skill is static: it cannot report how much remains. Do not invent a limit or retry a limit denial as if it were a transient failure.

This plugin cannot change campaigns, Accounts, bids or budgets, and cannot retrieve live campaign performance, organic ranking positions or backlinks. Explain the boundary when a request needs those operations, and do not call research tools to simulate a write action.

For a campaign build, a budget, SEO content, several markets or negative keywords, the campaign-keyword-plan, ad-budget-forecast, seo-content-keywords, market-comparison and negative-keyword-ideas skills hold the full workflow.
