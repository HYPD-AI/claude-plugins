---
name: hypd-get-started
description: Help someone new to HYPD for Microsoft Ads connect an Account and ask a first question. Use when the user has just added the plugin, asks how to get started, or has no Microsoft Ads Account connected yet. A concrete Microsoft Ads or Bing Ads question goes straight to that task instead.
---

# Get started with HYPD for Microsoft Ads

HYPD for Microsoft Ads reads the user's connected Microsoft Advertising (Bing Ads) Accounts: campaigns, ad groups, ads, keywords, search terms, budgets, bidding, targeting, conversion goals, UET tags, Performance Max asset groups and Microsoft's change history. It can also change them, each change after the user's approval.

## Show the steps

A new user has two steps: connect Microsoft Advertising and select Accounts, then take a first look at the campaigns. `hypd_show_getting_started` shows them and returns how many are done.

- Where Claude renders MCP Apps, the steps appear as a widget with a button each. Say in one sentence that the steps are shown above, and let the user click.
- Elsewhere, say which step is open. With one of two done, it is the first look at the campaigns.
- If the HYPD connector isn't connected yet, tell the user to connect it from this plugin's **Connectors** tab and sign in with their HYPD account.

An empty `msads_list_accounts` means no Microsoft Ads connection yet, unless `plan_notice` says that the user's plan holds Accounts back. Reconnecting the connector from the client's connector settings links the Microsoft account and picks Accounts.

## Reading and changing

Every Account starts read-only. To let Claude draft changes for an Account, its owner turns them on in the HYPD app. `msads_get_enable_changes_link` returns the link for one Account. Give it to the user. Only the owner can use it.

## When the user already knows what they want

If the user names a task, such as an audit, wasted spend, a drop in conversions or a budget change, use the matching skill instead of showing the steps. Answer questions about HYPD itself (accounts, plans, privacy) from `hypd_search_help` and cite the article.
