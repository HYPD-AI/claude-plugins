---
name: feed-audit
description: Audit a Google Merchant Center product feed. Reads approval totals, item issues by severity, account issues and the products that get the traffic, and ranks what to fix first. Use when the user asks for an audit or health check of their Merchant Center account or product feed.
---

# Feed audit

1. Call `merchant_list_shops` and copy the `shop_id`. If there are several shops, ask which one.
2. Call `merchant_summarize_issues`. `totals_by_status` counts products by approval, and `issues` lists each issue code with its severity, product count, sample offer ids and who has to act.
3. Call `merchant_account_issues`. A suspension or account warning outranks every item issue. An empty list means Google reports none.
4. For the three largest issues, call `merchant_product_status` on one sample each. The `product_name` is `accounts/<shop_id>/products/<id>`, where the id looks like `en~US~1234`: content language, feed label, offer id. Copy the language and label from a row of `merchant_list_disapproved_products`. The status carries Google's own description, detail and help link for the issue, and the destinations it affects.
5. Call `merchant_product_performance` for the last 30 days, ordered by `clicks`, and call `merchant_product_status` on the top ten. A top product blocked in Shopping ads or free listings is the most urgent finding.

## Read the numbers

- `truncated: true` means the scan stopped at `scanned_products`, so every count is a minimum. Say so next to the totals and report the counts as they are.
- One product can have several issues, so the issue counts don't add up to the number of products.
- `NOT_ELIGIBLE_OR_DISAPPROVED` products don't serve. `ELIGIBLE_LIMITED` products serve in some places only.
- Conversions in the performance report cover free listings only. 0 conversions is normal for a shop whose traffic comes from ads, so leave conversions out of the audit.
- An issue can block one destination and leave others alone. A personalized advertising policy issue, for example, can block Display and Demand Gen while Shopping ads and free listings stay approved.

## Report

Start with the share of scanned products that serve, are limited and are blocked. Then the issues in the order to fix them: account issues, issues that block Shopping ads or free listings by product count, then issues that only limit reach. For each one give the product count, three example products and the change to make.

One cause often explains many products. When hundreds share `landing_page_error`, look for one reason, such as removed pages, a changed address pattern or a block on Google's crawler, before going product by product.

HYPD can't change the feed. Say where each fix is made: the shop system, the feed or Merchant Center. For the full list of blocked products use `disapproved-products`.
