---
name: product-performance
description: Report Google Shopping performance from Merchant Center, with clicks, impressions and CTR by product, brand, category or week, and ads against free listings. Use when the user asks which products get the most Shopping traffic, which get impressions but no clicks, how free listings do, or how Shopping traffic changed.
---

# Product performance

1. Call `merchant_list_shops` and copy the `shop_id`. If there are several shops, ask which one.
2. Agree on the period. Default to the last 30 complete days.
3. Call `merchant_product_performance` with the `segments` the question needs:
   - Totals, ads against free listings: `["marketing_method"]`. `ORGANIC` is free listings.
   - Top products: `["offer_id", "title"]` with `order_by: "clicks"`.
   - Brands or categories: `["brand"]` or `["category_l1"]`.
   - Trend: `["week", "marketing_method"]`. A week row carries the week's Monday. Pick a period of whole weeks, or the first and last week look like drops.
4. Compare with the period before when the user asks what changed. Use two periods of equal length.

Products with impressions and no clicks: order by `impressions`, take up to 200 rows and keep those with `clicks` of 0. Ordering by `clicks` with `ASC` starts with products that were barely shown.

## Read the numbers

- Conversions and conversion value cover free listings only. On `ADS` rows they are always 0, whether or not the ads sell. Say that sales, cost and ROAS of Shopping ads are in Google Ads.
- Google returns conversion value on a separate row with the currency, 0 clicks and 0 impressions. Merge it into the row with the same segments. Amounts are micros: divide by 1,000,000. Different currencies don't add up.
- Conversions can be fractions, because one conversion is shared between clicks.
- Rows past `limit` are left out without a next page. Say when a list is the top 200 and not the whole feed.
- Work out CTR for a group as its total clicks divided by its total impressions.
- A row with an empty title, brand or category is traffic Google didn't assign.

## Report

Clicks, impressions and CTR for the period, split into ads and free listings, with the change if there is a comparison. Then the top products and the weak ones by title.

For a product with many impressions and a low CTR, look at price, image and title. The `price-and-visibility` skill has the price benchmark. For a product that lost its traffic, run `product-check`, since a disapproval stops it.
