---
name: ad-budget-forecast
description: Forecast clicks, impressions, CTR, CPC and cost for a list of keywords at a chosen bid and match type, and turn it into a budget recommendation. Use when the user asks how much a Google Ads campaign would cost, what budget they need, how many clicks they can get, or which bid to start with.
---

# Forecast ad traffic and budget

1. Get the keywords. Use the user's list, or a plan from earlier in the conversation. Up to 500 keywords fit in one call.
2. Get the market (country and language), the match type (`exact`, `phrase` or `broad`) and a maximum CPC in USD. If the user has no bid in mind, use the low and high top-of-page bids from `keyword_search_volume` or an earlier ideas result to propose two or three bid levels, and ask before running more than one.
3. Call `keyword_ad_forecast` with `keywords`, `max_cpc`, `match_type`, `country`, `language` and `forecast_window` (`next_week`, `next_month` or `next_quarter`; default `next_month`). Each bid level or match type is a separate fresh lookup, so keep scenarios to what the user needs.
4. Re-read the stored forecast with `result_id` and `order_by: "cost"` or `"clicks"` to find the keywords that take most of the budget.

## Present

A short summary per scenario: total impressions, clicks, average CPC and cost for the window, then the monthly budget it implies. Below it, the 10 keywords with the most cost and their clicks. Recommend a starting budget and bid, and name any keywords whose cost per click looks out of line. Forecast money values are in USD. These are estimates for planning, not guarantees.
