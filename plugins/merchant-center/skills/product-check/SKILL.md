---
name: product-check
description: Check one product in Google Merchant Center, with its submitted title, price, availability and identifiers, its approval status per destination, and its issues. Use when the user names one product, offer id or SKU and asks whether it is approved, why it isn't showing, or what data Google has for it.
---

# Check one product

1. Call `merchant_list_shops` and copy the `shop_id`. If there are several shops, ask which one.
2. Build the `product_name`: `accounts/<shop_id>/products/<id>`, where the id looks like `en~US~1234`, made of content language, feed label and offer id. A title or a bare offer id is not a product name.
   - With an offer id, take the language and label from any row of `merchant_list_disapproved_products` or `merchant_price_competitiveness`.
   - With a title only, look for it in `merchant_product_performance` ordered by `clicks`, then in the disapproved products. `merchant_list_products` has no search and returns 5 products per page, so if neither list has the title, ask for the offer id.
3. Call `merchant_get_product`. It returns the submitted data under `productAttributes` and the approval state under `productStatus`, so one call answers most questions. `merchant_product_status` returns the approval state alone.
4. `found: false` means the shop has no such product. Report it as missing.

## What to check

- **Status per destination.** `destinationStatuses` lists the approved, pending and disapproved countries for Shopping ads, free listings, Display and the others. A product can be approved for Shopping ads and blocked elsewhere.
- **Issues.** Severity is set per destination. `NOT_IMPACTED` means the product still serves there.
- **Price.** `amountMicros` divided by 1,000,000 is the amount. When `salePrice` is set, compare that with the price on the product page too.
- **Availability.** `OUT_OF_STOCK` products can be approved and still get little or no traffic.
- **Identifiers.** Missing `gtins`, brand or `mpn` make it harder for Google to match a branded product. A handmade or own-brand product may have no GTIN.
- **Title and images.** Say whether the title names brand, product type and the attributes people search for, such as size or color.

## Answer

Say first whether the product can show in Shopping ads and in free listings, and in which countries. Then the issues with the fix for each, then what is missing in its data. The data is what the shop submitted, so a difference from the live product page is a finding of its own. HYPD doesn't open the page.
