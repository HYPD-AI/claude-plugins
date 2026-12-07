# Google Ads Audit & Management by HYPD

Audit and manage your Google Ads Accounts in plain language with Claude. Connect an Account, then ask for an audit, where the budget leaks, why conversions dropped, whether conversion tracking is set up, or for a change such as new negative keywords, a budget raise or a new campaign.

## What it does

- **Account audits**: campaigns, settings, budgets, bidding, ads and keywords, with what spends and what converts.
- **Wasted spend**: search terms and keywords that cost money without a conversion.
- **Performance reports**: a week or a month by campaign, ad group, ad or keyword, against the period before.
- **Performance drop diagnosis**: sizes a drop and finds the campaign, device, search term or change behind it.
- **Conversion tracking checks**: which conversion actions exist, which count for bidding and which recorded anything.
- **Change history**: what was changed in the Account in the last 30 days, by whom, and what HYPD changed.
- **Performance Max reviews**: asset groups, ad strength, assets, search themes and search terms.
- **Shopping performance**: products by cost and revenue, product groups and Merchant Center links.
- **Keywords and negatives**: add, pause or rebid keywords, add negative keywords, build and attach shared negative lists.
- **Pause, budget and bid changes**: pause or enable campaigns, ad groups and ads, set daily budgets, change bid strategies and targets.
- **Ads and assets**: write and edit responsive search ads, sitelinks, callouts and structured snippets, and find disapproved ads.
- **Campaign builds**: a new Search or Performance Max campaign with budget, bidding, locations, languages, ad groups or asset groups.

## Use it

In Claude Code: `/plugin marketplace add HYPD-AI/claude-plugins`, then `/plugin install hypd-google-ads@hypd`. In claude.ai, Cowork or the desktop app, add it from **Plugins**.

1. Install the plugin, then connect **HYPD for Google Ads** from the plugin's **Connectors** tab and sign in with your HYPD account.
2. Connect Google Ads in HYPD and select the Accounts Claude may see.
3. Ask, for example: "Audit my Google Ads Account", "Which search terms cost money last month without a conversion?" or "Raise the daily budget of my best campaign by 20%".

## Changes

Every Account starts read-only. Its owner turns changes on per Account in the HYPD app. A change goes through three steps: Claude drafts it and Google dry-runs it, you approve it in chat, and only then does HYPD apply it to Google.

Campaigns, ad groups, ads and keywords are paused, not removed. A draft removes only what it names among negative keywords, list items and targeting or exclusion entries, and the product group or listing filter branches it rebuilds. A new campaign lands paused with everything in it enabled, so enabling the campaign starts it.

HYPD logs every applied change, and most can be undone from chat. An undo pauses what a draft created, such as a new campaign, ad or keyword, and removes a negative keyword it added. Three limits: an uploaded image or video stays in the asset library, undoing a new conversion action removes it for good, and a shared list attached in the draft that created it comes off with a new draft, not with the undo.

## Data

The plugin's skills are instructions only. Your Google Ads data is read and written through HYPD's MCP server at `googleads.hypd.ai`, using the access you grant when you connect. Google keeps change history for 30 days, so the tools can't see older changes. See the [privacy policy](https://www.hypd.ai/privacy).

HYPD AI is an independent product and is not affiliated with or endorsed by Google. Google Ads is a trademark of Google LLC.
