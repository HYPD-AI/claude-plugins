---
name: price-and-visibility
description: Compare a shop's prices with Google's price benchmark and its Shopping visibility with competitors, from Merchant Center's market reports. Use when the user asks whether their prices are competitive, which products are priced above the market, who their Google Shopping competitors are, or how visible they are in a category and country.
---

# Prices and visibility

Both reports need Market Insights turned on in Merchant Center. Call `merchant_list_shops` first and copy the `shop_id`. If there are several shops, ask which one.

## Prices against the benchmark

1. Call `merchant_price_competitiveness` with `page_size: 200`. Each row has the product's `price` and Google's `benchmarkPrice` for one country. Amounts are micros: divide by 1,000,000.
2. Work out the gap per product: price minus benchmark, divided by benchmark. Compare only within one currency.
3. The rows come in no order of importance, and there is no sorting. Read two pages with `next_page_token`, 400 products, say how many the comparison covers and offer to continue.
4. Call `merchant_product_performance` for the last 30 days, ordered by `clicks` with `limit: 200`, and match on `offerId`. List the products above the benchmark by their clicks, then the rest by the size of the gap.

The benchmark is Google's figure for the same product at other shops. It leaves out the shop's margin, so report the gap and leave the price decision to the user. A product missing from the report has no benchmark.

## Visibility against competitors

1. Settle the country and the category. The category is an id from Google's product taxonomy. The top-level ones: 1 Animals & Pet Supplies, 166 Apparel & Accessories, 8 Arts & Entertainment, 537 Baby & Toddler, 111 Business & Industrial, 141 Cameras & Optics, 222 Electronics, 412 Food, Beverages & Tobacco, 436 Furniture, 632 Hardware, 469 Health & Beauty, 536 Home & Garden, 5181 Luggage & Bags, 772 Mature, 783 Media, 922 Office Supplies, 5605 Religious & Ceremonial, 2092 Software, 988 Sporting Goods, 1239 Toys & Games, 888 Vehicles & Parts.

   If the user names none, find the shop's largest category with `merchant_product_performance`, `segments: ["category_l1"]`, ordered by `clicks`.
2. Call `merchant_competitive_visibility` with the view that fits:
   - `competitors`: about ten shops similar in size to the user's. The user's own row has `isYourDomain: true`. The `rank` here is a place within this short list, not in the market.
   - `top_merchants`: the most visible shops in the category. If the user's shop is missing, it is outside the top list, and the report doesn't say how far.
   - `benchmark`: one row per day, the shop's trend against the category's.
3. Keep `limit` at 50 or more. Rows of the first two views come in alphabetical order, so a small limit drops high-ranked shops. Sort by `rank`, where 1 is the most visible, and use `pageOverlapRate` across both views to find the shops the user meets most. For `benchmark`, set `limit` to at least the number of days.

How to read a row:

- `pageOverlapRate`: how often the competitor's offers appear on the same page as the user's.
- `higherPositionRate`: how often the competitor was placed above the user.
- `relativeVisibility`: the competitor's visibility compared with the user's, which is 0 on the user's own row. Values sit close to 0, so use `rank` for the order.
- `adsOrganicRatio`: ads impressions against organic ones, rounded by Google.
- The two trend fields in `benchmark` show change since the first day of the period, not a level. 0 on the first day is the starting point.

## When the report is empty

No rows can mean that Market Insights is off, that the shop has no traffic in that category and country, or that the period is too short. Say which of these you could rule out, and that the shop's competitors stay unknown.
