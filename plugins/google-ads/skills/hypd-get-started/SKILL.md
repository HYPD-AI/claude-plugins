---
name: hypd-get-started
description: Help someone new to HYPD for Google Ads connect an Account and ask a first question. Use when the user has just installed the plugin, asks how to get started, or has no Google Ads Account connected yet. A concrete Google Ads question goes straight to that task instead.
---

# Get started with HYPD for Google Ads

HYPD for Google Ads reads the user's connected Google Ads Accounts: campaigns, ad groups, ads, keywords, search terms, budgets, bidding, conversion actions, Performance Max asset groups and Google's change history. It can also change them, each change after the user's approval.

## Show the steps

Call `hypd_show_getting_started`. It returns the user's own steps: connect Google Ads and select Accounts, then find the search terms that spend without converting. Finished steps come back marked done.

- Where Claude renders MCP Apps, the steps appear as a widget with a button each. Say in one sentence that the steps are shown above, and let the user click.
- Elsewhere, list the steps with their links and prompts.
- If the HYPD connector isn't connected yet, tell the user to connect it from this plugin's **Connectors** tab and sign in with their HYPD account.

An empty `gads_list_accounts` means no Google Ads connection yet, or one that needs renewing. `connection_notice` in the result says which, with the link.

## Reading and changing

Every Account starts read-only. To let Claude draft changes for an Account, its owner turns them on in the HYPD app. `gads_get_enable_changes_link` returns the link for one Account. Give it to the user. Only the owner can use it.

## When the user already knows what they want

If the user names a task, such as an audit, wasted spend, a drop in conversions or a budget change, use the matching skill instead of showing the steps. Answer questions about HYPD itself (accounts, plans, privacy) from `hypd_search_help` and cite the article.
