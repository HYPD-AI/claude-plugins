# Meta Ads Audit & Management by HYPD for Facebook & Instagram Ads

Audit and manage your Meta ad accounts in plain language with Claude. Connect an ad account, then ask for an audit, a weekly report, why results dropped, which creatives work, who your ads reach, whether the pixel is set up, or for a change such as a pause, a budget raise, new ad copy or a new campaign.

## What it does

- **Account audits.** Campaigns, ad sets, ads, budgets, bidding and Meta's own recommendations, with what spends and what converts.
- **Performance reports.** A week or a month by campaign, ad set or ad, against the period before.
- **Performance drop diagnosis.** Sizes a drop and finds the campaign, ad set, ad, placement or change behind it.
- **Creative analysis.** Ads by results and cost, each ad's copy and media, and signs of creative fatigue.
- **Audience and placement breakdowns.** Age, gender, country, region, Facebook against Instagram, placement, device and hour of day.
- **Tracking checks.** Pixels and the events they receive from browser and Conversions API, custom conversions, and what each ad set optimizes for.
- **Change history.** Meta's own change log, what HYPD changed, and undo.
- **Pause, budget and bid changes.** Pause or enable campaigns, ad sets and ads, set budgets, change bid strategies, caps and minimum ROAS, archive.
- **Ads and creative changes.** Edit an ad's text, link, button, image or video, and copy campaigns, ad sets or ads.
- **Audiences and targeting.** Change an ad set's locations, age, gender, interests and audiences, and create custom audiences, lookalikes and custom conversions.
- **Campaign builds.** A new campaign with ad sets and ads, or new ad sets and ads in an existing one.

## Use it

In Claude Code: `/plugin marketplace add HYPD-AI/claude-plugins`, then `/plugin install hypd-meta-ads@hypd`. In claude.ai, Cowork or the desktop app, add it from **Plugins**.

1. Install the plugin, then connect **HYPD for Meta Ads, Facebook Ads & Instagram Ads** from the plugin's **Connectors** tab and sign in with your HYPD account.
2. Sign in with Facebook and select the ad accounts Claude may see.
3. Ask, for example: "Audit my Meta ad account", "Which ads show creative fatigue?" or "Raise the daily budget of my best campaign by 20%".

## Changes

Every ad account starts read-only. Its owner turns changes on per ad account in the HYPD app, and Meta takes changes only from a connection with its "Make changes" permission. A change goes through three steps: Claude drafts it, you approve it in chat, and only then does HYPD apply it to Meta. Meta dry-runs most drafts when they are recorded. It first sees copies, audiences, custom conversions and deletes at apply.

A new campaign lands paused with everything inside it active, so enabling the campaign starts it. Everything added to an existing campaign lands paused, and so does every copy.

HYPD logs each applied change, and most can be undone from chat. An undo puts a status, budget, bid strategy, ad or targeting back, archives what a build or copy created, and deletes a new audience or custom conversion. Two things have no undo. Meta lets an archived campaign, ad set or ad only be deleted, not turned on again. And a delete stays: Meta keeps nothing of a deleted audience, and archives a deleted custom conversion.

The only objects a change deletes are custom audiences and custom conversions. A targeting change can remove locations, interests and audiences from an ad set.

## Data

The plugin's skills are instructions only. Your Meta Ads data is read and written through HYPD's MCP server at `facebookads.hypd.ai`, using the access you grant when you connect. Meta's change log names the people who made changes in the ad account. See the [privacy policy](https://www.hypd.ai/privacy).

HYPD AI is an independent product and is not affiliated with or endorsed by Meta. Meta, Facebook and Instagram are trademarks of Meta Platforms, Inc.
