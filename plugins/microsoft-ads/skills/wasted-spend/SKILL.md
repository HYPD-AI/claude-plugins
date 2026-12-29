---
name: wasted-spend
description: Find search terms and keywords in Microsoft Ads (Bing Ads) that cost money without converting. Use when the user asks where the budget leaks, which keywords to pause, or which negative keywords to add.
---

# Wasted spend

1. Call `msads_list_accounts` and copy the Account's `account_id`. If several Accounts match, ask which one.
2. Pick the window. Default to the last 30 full days. A shorter window has too few clicks per term to judge.
3. Call `msads_get_search_terms`. Each row has the `SearchQuery`, the `Keyword` it matched, both match types, spend, clicks and conversions. Sort by `Spend` yourself.
4. Call `msads_get_keyword_performance` for the keywords behind those terms.
5. If the Account has no conversions at all in the window, stop and check tracking with the `conversion-tracking-check` skill. Without conversions nothing here separates waste from missing tracking. Relevance is then the only test left.
6. Read the negatives already in place. Every candidate you propose, even a single one, has been checked against them:
   - `msads_list_negative_keywords` with `entity_type` `campaign`, and again with `ad_group` and the `campaign_id`.
   - `msads_list_negative_keyword_lists`, then `msads_get_negative_keyword_lists` with the list ids. It also names the campaigns each list is attached to.

## Sort the terms

- **Irrelevant.** The term has nothing to do with what the business sells, such as jobs, free, a competitor's login. A negative keyword candidate.
- **Relevant, no conversion yet.** Compare its spend with the Account's cost per conversion. Below that, the term has not had enough clicks to judge.
- **Relevant and expensive.** A bid, an ad or a landing page question, not a negative.

Put every term with spend in one group. Ask the user when a term's relevance depends on what they sell.

`DeliveredMatchType` of `Exact (close variant)` or `Phrase (close variant)` means Microsoft matched a variant of the keyword. An irrelevant term from a close variant needs a negative. A tighter match type won't stop it.

## Report

Total spend of the terms with no conversion, as a share of the spend of all terms in the report. Then a table of the candidates with term, campaign, ad group, clicks, spend and the match type you propose. Microsoft takes negative keywords as `EXACT` or `PHRASE` only. A phrase negative blocks every search that contains the words in that order. An exact one blocks that search alone.

Microsoft's report holds only terms with a significant number of clicks in the last 30 days. So the terms add up to less than the campaign's spend, and an older window comes back thin. Say so, and say when `truncated` is true or `rows_left_out` is set. Money is in the Account's currency.

To add the negatives or pause keywords, use the `keywords-and-negatives` skill.
