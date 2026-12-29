---
name: ads-link-check
description: Check which Google Ads accounts a Merchant Center shop is linked to and why Shopping ads show nothing. Use when the user asks about the link between Merchant Center and Google Ads, or why their products as a whole don't show on Google Shopping or in Shopping and Performance Max ads.
---

# Google Ads link check

1. Call `merchant_list_shops` and copy the `shop_id`. If there are several shops, ask which one.
2. Call `merchant_ads_links`. Each link has the `google_ads_id`, its `state`, and `connected_in_hypd`. Compare the id with the Google Ads account the user means.
3. When Shopping ads show nothing, go through the causes in this order:
   - **No link, or a link that isn't `active`.** Campaigns in that account can't use the feed. The link is requested in one product and accepted in the other, by someone with admin access.
   - **Account issues.** Call `merchant_account_issues`. A suspension stops everything.
   - **Blocked products.** Call `merchant_summarize_issues` for the approval totals. `merchant_product_status` on a sample shows whether Shopping ads are among the blocked destinations.
   - **No ads traffic.** Call `merchant_product_performance` with `segments: ["marketing_method"]` for the last 30 days. Clicks on the `ADS` row mean the ads do run, and the question is about one campaign or product.
4. If all four are fine, the cause is in Google Ads: a paused campaign, budget, bids, targeting or product groups. These tools don't read campaigns.

## Answer

Say which Google Ads accounts are linked and whether each link is active. Then the first cause that applies, with the numbers, and who has to act where.

`connected_in_hypd: false` only means HYPD can't read that Google Ads account. It has no effect on the ads. HYPD can't create, accept or remove a link.
