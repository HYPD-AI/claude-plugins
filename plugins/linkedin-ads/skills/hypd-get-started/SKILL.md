---
name: hypd-get-started
description: Help someone new to HYPD for LinkedIn Ads connect an ad account and ask a first question. Use when the user has just added the plugin, asks how to get started, or has no LinkedIn ad account connected yet. A concrete LinkedIn Ads question goes straight to that task instead.
---

# Get started with HYPD for LinkedIn Ads

HYPD for LinkedIn Ads reads the user's connected LinkedIn ad accounts: campaigns, ad sets, ads, performance, who the ads reached by job title, seniority, industry and company, audience sizes and ad previews. It only reads. Changes happen in Campaign Manager.

## Show the steps

A new user has two steps: connect LinkedIn Ads and select ad accounts, then take a first look at how the campaigns performed. `hypd_show_getting_started` shows them and returns how many are done.

- Where Claude renders MCP Apps, the steps appear as a widget with a button each. Say in one sentence that the steps are shown above, and let the user click.
- Elsewhere, say which step is open. With one of two done, it is the first look at the campaigns.
- If the HYPD connector isn't connected yet, tell the user to connect it from this plugin's **Connectors** tab and sign in with their HYPD account.

An empty `li_list_ad_accounts` means no LinkedIn Ads connection yet, unless `plan_notice` says that the user's plan holds ad accounts back. Reconnecting the connector from the client's connector settings signs in to LinkedIn and picks ad accounts. A viewer role on the ad account is enough.

## When the user already knows what they want

If the user names a task, such as an audit, a report, job titles or an audience size, use the matching skill instead of showing the steps. Answer questions about HYPD itself (accounts, plans, privacy) from `hypd_search_help` and cite the article. Some help articles describe all of HYPD, including changes to LinkedIn Ads and the Ad Library. This connector has neither.
