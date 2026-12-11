---
name: conversion-tracking-check
description: Check conversion tracking in a Google Ads Account. Lists the conversion actions, which ones count for bidding, how they count, and which recorded conversions. Use when the user asks whether conversion tracking works, what counts as a conversion, why conversions look too high or too low, or wants a new conversion action.
---

# Conversion tracking check

GAQL field names in this skill show `name`, `id` and `date` in braces, as in `campaign.{name}`. Send them to `gads_run_gaql` without the braces.

1. Call `gads_list_accounts` and copy the Account's `google_ads_id`. If several Accounts match, ask which one.
2. List the conversion actions:

   ```sql
   SELECT conversion_action.{id}, conversion_action.{name}, conversion_action.status,
     conversion_action.type, conversion_action.category, conversion_action.primary_for_goal,
     conversion_action.counting_type, conversion_action.include_in_conversions_metric,
     conversion_action.attribution_model_settings.attribution_model,
     conversion_action.click_through_lookback_window_days,
     conversion_action.value_settings.default_value
   FROM conversion_action WHERE conversion_action.status != 'REMOVED'
   ```

3. See which actions recorded anything, per campaign:

   ```sql
   SELECT campaign.{name}, segments.conversion_action_name, metrics.conversions,
     metrics.all_conversions, metrics.conversions_value
   FROM campaign WHERE segments.{date} DURING LAST_30_DAYS
   ```

4. Read the Account's goals:

   ```sql
   SELECT customer_conversion_goal.category, customer_conversion_goal.origin,
     customer_conversion_goal.biddable
   FROM customer_conversion_goal
   ```

## What to look for

- **What bidding optimizes to.** An action with `include_in_conversions_metric` true counts in `conversions`, and campaigns bid to it. The others show in `all_conversions` only.
- **Soft actions that count.** A page view or a click on a button counting next to a purchase inflates conversions and misleads bidding.
- **The same event twice.** A `WEBPAGE` action and a `GOOGLE_ANALYTICS_4_*` import of the same event, both counting.
- **Counting.** `MANY_PER_CLICK` fits purchases. For leads and sign-ups it counts one person several times, where `ONE_PER_CLICK` counts them once.
- **Actions that count and recorded nothing** in 30 days. The tag may be gone.
- **Values.** Purchases with one fixed `default_value` mean ROAS is not real revenue.
- `HIDDEN` actions are imports the Account does not use.

## Report

A table of the actions with name, source, category, counts for bidding or not, counting, and conversions in 30 days. Then the findings, each with the action's name. Say which actions the Account's `conversions` number is made of.

Say what this check can't see. The tools read the Account's configuration and what Google recorded. They can't see the website, whether the tag is on the site, or whether it fires on the right page. Tag Assistant and the Tag Manager container answer that.

## A new conversion action

`gads_draft_conversion_action_changes` adds one, as a Change Draft the user approves. It takes a name, the type `WEBPAGE` or `UPLOAD_CLICKS`, category, counting type, an optional default value, attribution model and lookback windows. Category, counting and value decide what counts as a result. Ask the user for them. Don't infer them.

1. Call the draft tool. The new action lands secondary unless `primary_for_goal` is true. Primary means campaigns that bid to that goal optimize to it.
2. Show the user the `diff`, with the `setup` the action needs, and any `warnings`, and ask for a yes. The draft carries the warning `UNDO_REMOVES_FOR_GOOD`. Its rule goes into `acknowledged_warnings` at the approval.
3. Call `gads_approve_change_draft` with the `draft_id` and the user's reply, word for word, as `user_confirmation`. Then `gads_apply_change_draft`.
4. For a `WEBPAGE` action, `landed` gives `send_to`, `conversion_id` and `conversion_label`. The Google tag on the site needs them. Hand them to the user.

Tell the user before they approve: an undo of a new conversion action removes it for good, because Google has no pause for one. The tools add conversion actions only. They can't edit or remove existing ones. If the draft answers that changes are turned off, call `gads_get_enable_changes_link` and give the user the link.
