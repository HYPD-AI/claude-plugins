---
name: wasted-spend
description: Find search terms and keywords in Google Ads that cost money without converting. Use when the user asks about wasted spend, irrelevant search terms, where the budget leaks, which keywords to pause, or which negative keywords to add.
---

# Wasted spend

GAQL field names in this skill show `name`, `id` and `date` in braces, as in `campaign.{name}`. Send them to `gads_run_gaql` without the braces.

1. Call `gads_list_accounts` and copy the Account's `google_ads_id`. If several Accounts match, ask which one.
2. Pick the window. Default to the last 30 days. A shorter window has too few clicks per term to judge.
3. Call `gads_get_report` with `report_type: "search_term"`, `additional_metrics: ["metrics.conversions", "metrics.conversions_value"]` and a `limit` of 500 or more. Without `additional_metrics` the report has clicks, cost and impressions only. Rows come highest cost first.
4. Call `gads_get_report` with `report_type: "keyword"` for the keywords behind those terms. It has conversions, status and match type.
5. Performance Max has its own search terms:

   ```sql
   SELECT campaign.{name}, campaign_search_term_view.search_term, metrics.cost_micros,
     metrics.clicks, metrics.conversions
   FROM campaign_search_term_view
   WHERE segments.{date} DURING LAST_30_DAYS
     AND campaign.advertising_channel_type = 'PERFORMANCE_MAX'
   ORDER BY metrics.cost_micros DESC LIMIT 200
   ```

6. Read the negatives already in place, so the list of proposals holds nothing that exists. Campaign negatives:

   ```sql
   SELECT campaign.{name}, campaign_criterion.keyword.text, campaign_criterion.keyword.match_type
   FROM campaign_criterion
   WHERE campaign_criterion.type = 'KEYWORD' AND campaign_criterion.negative = TRUE
   ```

   Shared lists come from `shared_set` with `shared_set.type = 'NEGATIVE_KEYWORDS'`, and their keywords from `shared_criterion`.

## Sort the terms

- **Irrelevant.** The term has nothing to do with what the business sells, such as jobs, free, a competitor's login. A negative keyword candidate.
- **Relevant, no conversion yet.** Compare its cost with the Account's cost per conversion. Below that, the term has not had enough clicks to judge.
- **Relevant and expensive.** A bid, an ad or a landing page question, not a negative.

Ask the user when a term's relevance depends on the business. Don't guess what they sell from the campaign names.

## Report

Total cost of the terms with no conversion, as a share of the window's spend. Then a table of the candidates with term, campaign, ad group, clicks, cost and the match type you propose for the negative. Say how many terms the report left out when `truncated` is true. Google hides low-volume search terms, so the terms never add up to the campaign's cost.

`gads_get_report` returns micros. Divide `metrics.cost_micros` by 1,000,000. `gads_run_gaql` returns the Account's currency as `metrics__cost`.

To add the negatives or pause keywords, use the `keywords-and-negatives` skill.
