---
name: audiences-and-targeting
description: Change who Meta ads reach on Facebook and Instagram, with the user's approval before anything reaches Meta. Changes an ad set's locations, age, gender, interests and audiences, creates custom audiences, lookalike audiences and custom conversions, and deletes unused ones. Use when the user asks to change targeting, exclude an audience, build a retargeting or lookalike audience, or set up a custom conversion.
---

# Audiences and targeting

Who sees the ads and what counts as a result are the user's to decide. Ask, don't infer them from earlier messages or from the ad account. A change reaches Meta in three steps: a Change Draft, the user's approval, the apply. Nothing reaches Meta before the last one.

1. Call `fb_list_ad_accounts` and copy the ad account's `account_id`.
2. Read what exists. `fb_get_object` with `object_type: "adset"` and `fields: ["targeting"]` has an ad set's full targeting. `fb_list_custom_audiences` has saved and lookalike audiences. `fb_list_pixels`, `fb_list_pages` and `fb_list_lead_forms` have the sources an audience can be built on.
3. Look ids up with `fb_search_targeting` and a `query`, such as "running shoes" or "Berlin". `type` narrows the kind, such as `adinterest`, `adbehavior` or `adgeolocation`. Results carry ids and audience sizes.

## Change an ad set's targeting

Call `fb_draft_targeting_changes` with up to 20 operations and a `reasoning`. Each names the `adset_id` and only what changes:

- `add_locations` and `remove_locations`, `add_excluded_locations` and `remove_excluded_locations`. Countries are two-letter codes. Regions and cities take keys from `fb_search_targeting`.
- `age_min`, `age_max` and `genders`, `all`, `male` or `female`.
- `add_interests`, each with `id` and `name`, and `remove_interest_ids`.
- `add_custom_audience_ids`, `remove_custom_audience_ids`, and the same pair for excluded audiences.
- `advantage_audience`, true or false.

Meta replaces an ad set's whole targeting, so HYPD reads it, applies the change and sends all of it. Everything else stays. Adding EU countries takes `dsa_payor` and `dsa_beneficiary` unless the ad set or ad account has them. Ask the user for both. A targeting change can restart learning. Meta dry-runs it.

## Create an audience

Call `fb_draft_audiences` with up to 10 operations. A `create` takes a `name` and a `source`:

- `website`: a `pixel_id`, `retention_days` from 1 to 180, and optionally `url_contains` or a pixel `event`.
- `page`, `instagram`, `lead_form` or `video`: the `ids` and an `event`, such as `page_engaged`, `ig_business_profile_engaged`, `lead_generation_submitted` or `video_view_50_percent`.
- `lookalike`: a `seed_audience_id` and `size_percent` from 1 to 20. It has no country and reaches where its ad sets target.

The source, the event and the days kept have no default. A `rename` takes the `audience_id` and the new `name`. An audience spends nothing until an ad set targets it. Meta first sees it at apply. HYPD checks pixels, Pages, audiences and the Custom Audience Terms before that.

## Create a custom conversion

Call `fb_draft_custom_conversions` with up to 10 operations. A `create` takes a `name`, the `pixel_id`, `counts_as` such as `LEAD` or `PURCHASE`, and `url_contains` or a `pixel_event`. It counts page views unless another event is named. Meta keeps 100 per ad account. The pixel and the rule are fixed once it is made, only name and description change later. Meta first sees it at apply.

## Delete an audience or custom conversion

Call `fb_draft_delete` with operations of `type`, `custom_audience` or `custom_conversion`, and `id`. One that an ad set still uses, paused ones included, is blocked until a targeting change takes it out. A delete has no undo. Meta keeps nothing of a deleted audience. It archives a deleted custom conversion, and `fb_list_custom_conversions` still lists it with `is_archived` true. Say this before the user approves.

## Approve and apply

1. Show the user the `diff`, current and proposed, and every entry in `warnings` or `blocked`. Ask for a yes.
2. Call `fb_approve_change_draft` with the `draft_id` and the user's reply, word for word, as `user_confirmation`, and the rule of each warning they saw in `acknowledged_warnings`. Don't write the confirmation for them. Where the draft's `next_step` says HYPD asks the user in a form, pass `summary` instead.
3. Call `fb_apply_change_draft` with the `draft_id`. HYPD reads the ad account again first and stops if it changed since the approval.

## When a draft is refused

- Changes are turned off for the ad account: call `fb_get_enable_changes_link` and give the user the link. Only the owner can use it.
- The connection lacks Meta's "Make changes" permission: the refusal carries the link where the owner grants it.
- `blocked` holds the reason. Fix the operation and send a new draft with `supersedes_draft_id`.

## After the apply

Say what landed. `fb_draft_revert` writes an ad set's old targeting back, deletes a new audience or custom conversion, and renames a renamed one back. A draft that created and renamed is undone in two drafts.
