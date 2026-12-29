# Microsoft Ads Audit & Management by HYPD for Bing Ads

Audit and manage your Microsoft Ads (formerly Bing Ads) Accounts in plain language with Claude. Connect an Account, then ask for an audit, where the budget leaks, why conversions dropped, whether your UET tag records, or for a change such as new negative keywords, a budget raise or a new campaign.

## What it does

- **Account audits**: campaigns, budgets, bidding, targeting, ads and keywords, with what spends and what converts.
- **Wasted spend**: search terms and keywords that cost money without a conversion.
- **Performance reports**: a week or a month by campaign, keyword or asset group, against the period before.
- **Performance drop diagnosis**: sizes a drop and finds the campaign, keyword, search term or change behind it.
- **Conversion tracking checks**: which conversion goals and UET tags exist, which ones record and which ones bidding uses.
- **Change history**: what was changed in the Account in the last 90 days, by whom, and what HYPD changed.
- **Performance Max reviews**: asset groups, their numbers, texts, images and search themes.
- **Keywords and negatives**: add, pause or rebid keywords, add negative keywords, build and attach shared negative lists.
- **Pause, budget and bid changes**: pause or enable campaigns, ad groups and ads, set daily budgets, change bid strategies and targets.
- **Ads and extensions**: write and edit responsive search ads, sitelinks, callouts and structured snippets, and find disapproved ads.
- **Targeting and settings**: locations, devices, ad schedule, languages, search partners and the Microsoft Audience Network.
- **Campaign builds**: a new Search or Performance Max campaign with budget, bidding, locations, languages, ad groups or asset groups.

## Use it

Add it from **Plugins** in Claude.

1. Add the plugin, then connect **HYPD for Microsoft Ads & Bing Ads** from the plugin's **Connectors** tab and sign in with your HYPD account.
2. Connect Microsoft Advertising in HYPD and select the Accounts Claude may see.
3. Ask, for example: "Audit my Microsoft Ads Account", "Which search terms cost money last month without a conversion?" or "Raise the daily budget of my best campaign by 20%".

## Changes

Every Account starts read-only. Its owner turns changes on per Account in the HYPD app, on a paid plan or during the free trial. A change goes through three steps: Claude drafts it and HYPD checks it against the Account, you approve it in chat, and only then does HYPD apply it to Microsoft. Microsoft Ads has no dry run, so a change Microsoft refuses shows up at the last step.

Campaigns, ad groups, ads and keywords are paused, not removed. A draft removes only negative keywords, locations and ad schedule windows. A new campaign lands paused with everything in it active, so enabling the campaign starts it.

HYPD logs every applied change, and most can be undone from chat. An undo puts settings back, pauses a keyword the draft added and removes a negative keyword it added. Two limits: a new campaign has no undo and stays paused in the Account, and a keyword or ad group that had no bid of its own keeps the one it got.

The tools can't upload images, change conversion goals or UET tags, or build Shopping and Audience campaigns.

## Data

The plugin's skills are instructions only. Your Microsoft Ads data is read and written through HYPD's MCP server, using the access you grant when you connect. The change history names the person who made a change by their Microsoft sign-in. The plugin's listing links HYPD's privacy policy.

HYPD AI is an independent product and is not affiliated with or endorsed by Microsoft. Microsoft, Bing and Microsoft Advertising are trademarks of the Microsoft group of companies.
