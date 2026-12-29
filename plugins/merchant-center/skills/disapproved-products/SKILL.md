---
name: disapproved-products
description: List disapproved products in Google Merchant Center with the reason, the affected destinations and the order to fix them in. Use when the user asks which products are disapproved or how to fix a disapproval, or names an item issue such as a price mismatch, a landing page error or a policy violation.
---

# Disapproved products

1. Call `merchant_list_shops` and copy the `shop_id`. If there are several shops, ask which one.
2. Call `merchant_summarize_issues` for the product count of each issue. `truncated: true` means the scan stopped at `scanned_products` and every count is a minimum.
3. Call `merchant_account_issues`. An account problem can block everything at once.
4. Call `merchant_list_disapproved_products` with `page_size: 60`. Each row has the `product_name`, title, brand and `itemIssues`, with the countries each destination is blocked in. `next_page_token` goes into `page_token` for the next page.
5. Read two pages, 120 products, and group the rows by issue code. Take the totals from step 2. If there are more pages, say how many products you read and offer to continue.
6. For the five largest issue codes, call `merchant_product_status` on one product each. It returns Google's description, detail and help link. One sample explains the issue for all its products, and a call for every product hits the rate limit.

## Which to fix first

1. Call `merchant_product_performance` for the last 30 days, ordered by `clicks` with `limit: 200`.
2. Call `merchant_product_status` on the ten products with the most clicks. The pages from step 5 cover only part of the list, so this finds the blocked top sellers. The `product_name` is `accounts/<shop_id>/products/<id>`, with the content language and feed label from a disapproved row and the `offerId` from the performance row, such as `en~US~1234`.
3. Match the other `offerId` values against the disapproved rows you read.

Fix these first: products with clicks that are now blocked in Shopping ads or free listings. They stopped serving recently. Next come the issues where one fix clears the most products. Products blocked only in other destinations, such as Display, come last. A product blocked for the whole period has no clicks, so its missing traffic says nothing about its value.

## Report

A table by issue: code in plain words, products affected, destinations blocked, example products, and the fix. Then the products to fix first, by title and offer id.

- For a landing page issue, name two or three products and ask the user to open their pages. These tools read Google's reports, not the shop's site.
- Fixes are made in the shop system, the feed or on the product page. HYPD can't edit products or request a review.
- For a policy issue, give Google's text and say that Google decides on approval. Some products can't be advertised at all.
- An issue with severity `NOT_IMPACTED` doesn't stop the product in that destination. Leave it for last.
- After a fix, Google has to read the product again before the status changes.
