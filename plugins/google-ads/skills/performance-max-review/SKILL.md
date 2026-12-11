---
name: performance-max-review
description: Review Performance Max campaigns in Google Ads. Reads asset groups, ad strength, assets, search themes and search terms, and edits asset groups with the user's approval. Use when the user asks about PMax performance, which asset group works, weak assets, PMax search terms, or wants to change an asset group.
---

# Performance Max review

GAQL field names in this skill show `name`, `id` and `date` in braces, as in `campaign.{name}`. Send them to `gads_run_gaql` without the braces.

1. Call `gads_list_accounts` and copy the Account's `google_ads_id`. If several Accounts match, ask which one.
2. Campaign totals come from `gads_get_report` with `report_type: "campaign"`. Performance Max campaigns have `campaign.advertising_channel_type = 'PERFORMANCE_MAX'` in a `gads_run_gaql` query.
3. Asset groups with their numbers:

   ```sql
   SELECT campaign.{name}, asset_group.{id}, asset_group.{name}, asset_group.status,
     asset_group.ad_strength, asset_group.final_urls, metrics.cost_micros,
     metrics.impressions, metrics.clicks, metrics.conversions, metrics.conversions_value
   FROM asset_group WHERE segments.{date} DURING LAST_30_DAYS
   ```

   An Account with many paused asset groups returns many rows. Add `AND asset_group.status = 'ENABLED'` to see what serves.
4. The assets of one asset group:

   ```sql
   SELECT asset_group.{name}, asset_group_asset.field_type, asset_group_asset.status,
     asset_group_asset.primary_status, asset.{id}, asset.type, asset.text_asset.text
   FROM asset_group_asset
   WHERE asset_group.{id} = 123 AND asset_group_asset.status != 'REMOVED'
   ```

   Numbers per asset come from the same resource with a date filter:

   ```sql
   SELECT asset_group.{name}, asset_group_asset.field_type, asset.{id}, metrics.impressions,
     metrics.clicks, metrics.cost_micros, metrics.conversions
   FROM asset_group_asset
   WHERE asset_group.{id} = 123 AND segments.{date} DURING LAST_30_DAYS
   ```

5. Search themes and audience signals:

   ```sql
   SELECT asset_group.{id}, asset_group_signal.search_theme.text,
     asset_group_signal.audience.audience
   FROM asset_group_signal WHERE asset_group.{id} = 123
   ```

6. Search terms the campaign matched:

   ```sql
   SELECT campaign.{name}, campaign_search_term_view.search_term, metrics.cost_micros,
     metrics.clicks, metrics.conversions
   FROM campaign_search_term_view
   WHERE segments.{date} DURING LAST_30_DAYS
     AND campaign.advertising_channel_type = 'PERFORMANCE_MAX'
   ORDER BY metrics.cost_micros DESC LIMIT 200
   ```

7. Where the campaign served, by network:

   ```sql
   SELECT campaign.{name}, segments.ad_network_type, metrics.cost_micros, metrics.clicks,
     metrics.conversions
   FROM campaign
   WHERE segments.{date} DURING LAST_30_DAYS
     AND campaign.advertising_channel_type = 'PERFORMANCE_MAX'
   ```

## What to look for

- Asset groups with cost and few conversions next to ones that convert, in the same campaign.
- `ad_strength` of `POOR`, and asset groups below Google's counts: 3 to 15 headlines, 1 to 5 long headlines, 2 to 5 descriptions, at least one `landscape` image, one square image and one logo.
- Assets whose `primary_status` is `NOT_ELIGIBLE`.
- Search terms that are the brand's own name. A campaign that mostly buys brand searches looks better than it is.
- Search terms with cost and no conversion.

## Report

A table of asset groups with status, ad strength, cost, conversions and cost per conversion. Then the findings, each with the asset group's name and id. Say what the numbers don't show. One impression holds several assets, so numbers per asset overlap and don't add up to the asset group. Google hides low-volume search terms, so the terms don't add up to the campaign's cost.

`gads_run_gaql` returns the Account's currency as `metrics__cost`.

## Change an asset group

`gads_draft_asset_group_changes` records a Change Draft. `edit_asset_group`, by `asset_group.{id}`, changes only what it names: name, URLs, status, text, images, videos, search themes and audiences. Each text list is the whole new set, so send the headlines that stay together with the new ones. `create_asset_group` adds one to an existing Performance Max campaign, and it lands paused.

1. Read the asset group's current state with the queries above.
2. Call the draft tool with a `reasoning` the user will read. Images and videos come from the Account's asset library by asset id.
3. Show the user the `diff`, any `warnings` and Google's verdict in `validation`, and ask for a yes.
4. Call `gads_approve_change_draft` with the `draft_id` and the user's reply, word for word, as `user_confirmation`. Then `gads_apply_change_draft`.

An image taken off an asset group stays in the library. A new image reaches the library through `gads_draft_asset_uploads`, from a public https URL. An upload has no undo. Which products an asset group serves is the `shopping-performance` skill's part. Negative keywords for the campaign are in `keywords-and-negatives`. If a draft answers that changes are turned off, call `gads_get_enable_changes_link` and give the user the link.
