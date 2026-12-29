---
name: campaign-keyword-plan
description: Build a keyword plan for a new Google Ads search campaign, with keywords grouped into ad groups, match types, volumes and bids. Use when the user is launching or restructuring a search campaign, asks which keywords to bid on, or wants ad groups for a product, service or landing page.
---

# Keyword plan for a search campaign

1. Get the inputs: what is advertised, the target country and language, and, if known, the monthly budget and the most the user would pay per click. Ask for the market if it's missing. Check with `keyword_locations_and_languages` when unsure whether a market is covered.
2. Write 5 to 20 seed keywords from the product or service: what it is, the problem it solves, and how buyers phrase it. The tools don't accept URLs, so turn a landing page into seed phrases yourself.
3. Call `keyword_find_ideas` once with all seeds. For more pages or another order, call `get_job_result` with the `job_id` from the answer, `page` and `sort_by: "search_volume"`. That doesn't use another lookup.
4. Drop ideas with the wrong intent: jobs, free, DIY, competitor brands unless the user wants them, and other markets. Keep the dropped terms for the negative-keyword-ideas skill.
5. Group the rest into ad groups of closely related keywords that one ad and one landing page can serve. Aim for 5 to 20 keywords per group.
6. Pick match types: exact or phrase for the high-intent core terms, broad only when the user has conversion tracking and smart bidding.

## Present

One table per ad group: keyword, match type, monthly search volume, competition, and low and high top-of-page bid. Give each group a one-line theme and the landing page it needs. Add the negative keywords found in step 4. If the user gave a budget, offer the ad-budget-forecast skill next. These are market estimates; don't promise clicks or conversions.
