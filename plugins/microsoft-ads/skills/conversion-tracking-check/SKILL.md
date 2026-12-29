---
name: conversion-tracking-check
description: Check conversion tracking in a Microsoft Ads (Bing Ads) Account. Lists the conversion goals and UET tags, which goals record, how they count and which ones bidding uses. Use when the user asks whether tracking or the UET tag works, what counts as a conversion, or why the conversion numbers look wrong.
---

# Conversion tracking check

1. Call `msads_list_accounts` and copy the Account's `account_id`. If several Accounts match, ask which one.
2. Call `msads_list_conversion_goals`.
3. Call `msads_list_uet_tags`. It returns every tag of the Microsoft customer the Account belongs to, so some may belong to other Accounts. A goal names its tag in `tagId`.
4. Call `msads_get_campaign_performance` for the last 30 days to see clicks and conversions next to the goals.

## Read the statuses

A goal's `trackingStatus`:
- `RecordingConversions`: the tag works and the goal recorded something in the last 7 days.
- `NoRecentConversions`: the tag works, and nothing was recorded in the last 7 days. The goal may be set up wrong, the tag may be missing on the conversion page, or nobody converted.
- `TagInactive`: Microsoft got no data from the tag in the last 24 hours, or the Account lost access to it.
- `TagUnverified`: Microsoft never got data from the tag. A new tag takes up to 24 hours.

A tag's own `trackingStatus` is `Active`, `Inactive` or `Unverified`, with the same meaning.

## What to look for

- **No goal at all.** Every report then shows zero conversions, and conversion bidding has nothing to learn from.
- **Goals excluded from bidding.** With `excludeFromBidding` true a goal is missing from `Conversions`, `Revenue` and every rate in the reports, and automated bidding ignores it. A purchase goal set this way explains a zero.
- **Soft goals that count.** A page view or time on site counting next to a purchase inflates conversions and misleads bidding.
- **The same event twice**, for example a `Url` goal and an `Event` goal on the same purchase.
- **Counting.** `All` counts every conversion after a click and fits purchases. `Unique` counts one per click and fits leads.
- **Values.** Purchases with `FixedValue` mean revenue and ROAS are not real revenue. `NoValue` leaves them at zero.
- **Paused goals** the user expects to work.
- **Conversion bidding on little data.** Microsoft asks for at least 30 conversions in 30 days before a target can hold.

## Report

A table of the goals with name, type, category, tag, tracking status, counted in reports or not, and counting. Then the findings, each with the goal's name. Say which goals the `Conversions` number is made of. The reports don't split conversions by goal, so say that you can't tell how many came from each.

Say what this check can't see. The tools read the Account's setup and what Microsoft recorded. They can't see the website or whether the tag sits on the right page. Microsoft's UET Tag Helper browser extension and the site's tag manager answer that.

These tools can't create or edit goals and tags. Give the user the exact change to make in Microsoft Advertising, under conversion tracking.
