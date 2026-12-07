---
name: ads-and-creative-changes
description: Change Meta ads on Facebook and Instagram and copy campaigns, ad sets or ads, with the user's approval before anything reaches Meta. Edits an ad's primary text, headline, description, link, call to action, image or video. Use when the user asks to rewrite ad copy, swap an image or video, fix a link, change the button, duplicate an ad into another ad set, or copy a campaign.
---

# Ads and creative changes

A change reaches Meta in three steps: a Change Draft, the user's approval, the apply. Nothing reaches Meta before the last one.

1. Call `fb_list_ad_accounts` and copy the ad account's `account_id`.
2. Find the ads with `fb_get_ads`, and read what each one says now with `fb_get_creative` and its `ad_id`. Show the user the current text before proposing a new one.

## Change an ad

3. Call `fb_draft_ad_changes` with up to 10 operations and a `reasoning`. Each operation names the `ad_id` and only what changes: `primary_text`, `headline`, `description`, `link`, `call_to_action` such as `LEARN_MORE`, `SHOP_NOW` or `SIGN_UP`, and `image_url` or `image_hash` for an image, or `video_url` for a video. Media links are public https links. An image ad can become a video ad and the other way round.

What the user should know before they approve:

- Each ad gets a new creative copied from its current one with the change, and keeps its id, status and history.
- Meta reviews the ad again.
- The new post starts without the likes and comments of the old one.
- Learning may restart.

What is refused: dynamic creative, ads built on an existing post, catalog ads and political ads. A carousel changes only its primary text, link and button.

## Copy a campaign, ad set or ad

3. Call `fb_draft_duplicate` with up to 10 operations and a `reasoning`. Each operation names the `level`, `campaign`, `adset` or `ad`, and the `id`.
   - Every copy lands paused. A deep copy, the default for a campaign or ad set, keeps the status of the ad sets and ads inside it, and Meta copies at most 3 ads at once.
   - An ad set copy can go into another campaign with the same objective, `destination_campaign_id`, and target other `locations`, with keys from `fb_search_targeting`.
   - An ad copy can go into another ad set, `destination_adset_id`.
   - `name_suffix` sets what the copy's name ends with.

   Meta has no dry run for a copy. HYPD checks the source, the destination, who holds the budget and the size, and Meta first sees the copy at apply.

## Approve and apply

4. Show the user the `diff`, current and proposed, and every entry in `warnings` or `blocked`. For an ad change, show the old and the new text side by side. Ask for a yes.
5. Call `fb_approve_change_draft` with the `draft_id` and the user's reply, word for word, as `user_confirmation`, and the rule of each warning they saw in `acknowledged_warnings`. Don't write the confirmation for them. Where the draft's `next_step` says HYPD asks the user in a form, pass `summary` instead.
6. Call `fb_apply_change_draft` with the `draft_id`. HYPD reads the ad account again first and stops if it changed since the approval.

A copy lands paused, so nothing spends until the user enables it. Enabling is its own draft with `fb_draft_status_changes`, in the `pause-budget-and-bid-changes` skill.

## Writing the copy

Write for the user's offer and audience, not from a template. Ask for what the tools can't know: the offer, the audience, the tone, claims that need proof. `fb_get_policy` has Meta's advertising policies with their links, for claims about health, money, housing or jobs. Give two or three variants when the user wants to test, and say that each variant is its own ad.

## When a draft is refused

- Changes are turned off for the ad account: call `fb_get_enable_changes_link` and give the user the link. Only the owner can use it.
- The connection lacks Meta's "Make changes" permission: the refusal carries the link where the owner grants it.
- `blocked` holds the reason. Fix the operation and send a new draft with `supersedes_draft_id`.

## After the apply

Say what landed. `fb_draft_revert` puts the old creatives back, and archives what a copy created. An archive can't be reversed.
