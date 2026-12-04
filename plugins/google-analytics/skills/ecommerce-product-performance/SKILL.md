---
name: ecommerce-product-performance
description: Compare products in Google Analytics 4 by views, add-to-carts, purchases and revenue. Use when the user asks which products sell best, which get viewed but not bought, or how the shop's product mix performed.
---

# E-commerce product performance

1. Call `ga4_list_account_summaries` and copy the property's id, `properties/<digits>`, from its row. If several properties match, ask which one.
2. Call `ga4_get_ecommerce_performance` for the period, by default the last 28 complete days. It returns items viewed, added to cart and purchased, and item revenue per product name, ordered by revenue.
3. No rows means the property collects no item data. Say so. Don't read it as zero sales.
4. For each product, work out the rates and keep the arithmetic visible: added to cart divided by viewed, and purchased divided by added to cart.
5. For a split the preset lacks, such as by item category or brand, use `ga4_run_report` with item fields from `ga4_get_metadata` with `search: "item"`.

## Report

- Top products by revenue, with units purchased.
- Products with many views and few add-to-carts: price, images or description may put buyers off.
- Products with many add-to-carts and few purchases: look at stock, shipping cost and checkout.

Name the currency, which the report returns under `metadata`. This report has no transaction counts and no split by source or campaign. Item revenue is what GA4 received in purchase events, so it can differ from the shop system's numbers.
