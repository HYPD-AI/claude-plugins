---
name: funnel-analysis
description: Build a funnel in Google Analytics 4 from ordered steps and find where users drop off. Use when the user asks about a checkout, sign-up or onboarding funnel, drop-off between steps, or how many users get from one event or page to another.
---

# Funnel analysis

1. Call `ga4_list_account_summaries` and copy the property's id, `properties/<digits>`, from its row. If several properties match, ask which one.
2. Agree on the steps. Ask the user for the journey, or propose one from the property's own events: call `ga4_run_report` with `dimensions: ["eventName"]` and `metrics: ["eventCount"]` to see which events exist. Don't assume an event name the property doesn't send.
3. Call `ga4_run_funnel_report` with the steps in order. A step on an event looks like this:

   ```json
   { "name": "Add to cart", "filterExpression": { "funnelEventFilter": { "eventName": "add_to_cart" } } }
   ```

   A step on a page uses `funnelFieldFilter` with the field `unifiedPagePathScreen` and a `stringFilter`, such as `BEGINS_WITH` and `/pricing`. Google rejects `pagePath` inside funnel steps.
4. To see where one group loses more users, add `funnel_breakdown` with a `breakdownDimension` such as `{ "name": "deviceCategory" }`. Each step then has a row per value and a `RESERVED_TOTAL` row for all users.

## Report

Show a table with one row per step: users who reached it (`activeUsers`), the share that went on to the next step (`funnelStepCompletionRate`) and the users and share that left (`funnelStepAbandonments`, `funnelStepAbandonmentRate`). The last step has no next step, so its completion rate of 1 means nothing. Name the step with the largest loss and what to look at there. If a breakdown shows one device or channel losing far more users at a step, lead with that.

Google's `metricHeaders` can list the metrics twice while each row has one value per metric. Read the values in order against the first set of headers. The funnel counts users, not sessions. It is a closed funnel: only users who did the first step count, and a user counts at a later step only after doing the earlier ones in order. A result returns at most 250 rows. If it says `truncated`, lower the breakdown's `limit`.
