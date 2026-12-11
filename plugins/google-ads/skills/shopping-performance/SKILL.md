---
name: shopping-performance
description: Review Shopping and product performance in Google Ads. Reads products by cost, clicks, conversions and revenue, the Merchant Center links, and product groups or listing filters. Use when the user asks which products sell through Google Ads, which products waste budget, about Google Shopping performance, or wants to change which products a campaign serves.
---

# Shopping performance

GAQL field names in this skill show `name`, `id` and `date` in braces, as in `campaign.{name}`. Send them to `gads_run_gaql` without the braces.

1. Call `gads_list_accounts` and copy the Account's `google_ads_id`. If several Accounts match, ask which one.
2. Call `gads_list_merchant_center_links`. Shopping and Performance Max campaigns need an `active` link to serve products. `connected_in_hypd` says whether the user also connected that Merchant Center account to HYPD.
3. Products with their numbers, from Shopping and from Performance Max campaigns with a feed:

   ```sql
   SELECT segments.product_item_id, segments.product_title, segments.product_brand,
     metrics.cost_micros, metrics.impressions, metrics.clicks, metrics.conversions,
     metrics.conversions_value
   FROM shopping_performance_view
   WHERE segments.{date} DURING LAST_30_DAYS
   ORDER BY metrics.cost_micros DESC LIMIT 200
   ```

   No rows means no campaign served products in the window. Say so. Don't read it as zero sales. `segments.product_type_l1` and `segments.product_category_level1` group by type and category, and `campaign.{name}` splits by campaign.
4. Which campaigns have a feed:

   ```sql
   SELECT campaign.{name}, campaign.status, campaign.advertising_channel_type,
     campaign.shopping_setting.merchant_id, campaign.shopping_setting.feed_label
   FROM campaign
   WHERE campaign.advertising_channel_type IN ('SHOPPING', 'PERFORMANCE_MAX')
     AND campaign.status != 'REMOVED'
   ```

   A row without `campaign__shopping_setting__merchant_id` has no feed.
5. The product groups of a Shopping ad group:

   ```sql
   SELECT campaign.{name}, ad_group.{id}, ad_group.{name}, ad_group_criterion.criterion_id,
     ad_group_criterion.listing_group.type, ad_group_criterion.cpc_bid_micros,
     ad_group_criterion.negative
   FROM ad_group_criterion WHERE ad_group_criterion.type = 'LISTING_GROUP'
   ```

   The listing filters of a Performance Max asset group come from `asset_group_listing_group_filter`, with `asset_group_listing_group_filter.type` and `asset_group_listing_group_filter.listing_source`.

## Report

- Top products by revenue, with cost and value divided by cost.
- Products with cost and no conversion. Compare the cost with the product's price before calling it waste.
- Products with many impressions and few clicks. Price, image or title may put buyers off.

`gads_run_gaql` returns the Account's currency as `metrics__cost`. Revenue is what the conversion actions recorded, so it can differ from the shop system. These tools hold no feed data: no disapprovals, no prices, no stock. That is Merchant Center's side.

## Change which products serve

Both tools record a Change Draft and take the whole new tree, not a single edit.

- `gads_draft_product_group_changes` sets a Shopping ad group's product groups and their bids, by `ad_group.{id}`.
- `gads_draft_listing_filter_changes` sets which products a Performance Max asset group serves, by `asset_group.{id}`. It has no bids. Without a feed on the campaign the draft refuses.

A tree is a unit, or a subdivision whose children split on one dimension: brand, item id, product type, custom label or category. Exactly one child has no value and catches everything else.

1. Read the current tree with the queries above.
2. Call the draft tool with the whole new tree and a `reasoning` the user will read. HYPD changes only the branches that differ. Tell the user that a branch whose shape changes is removed and built again, so that branch starts without history.
3. Show the user the `diff` and any `warnings`. A value no product in the feed has comes with a warning.
4. Call `gads_approve_change_draft` with the `draft_id` and the user's reply, word for word, as `user_confirmation`. Then `gads_apply_change_draft`.

If a draft answers that changes are turned off, call `gads_get_enable_changes_link` and give the user the link.
