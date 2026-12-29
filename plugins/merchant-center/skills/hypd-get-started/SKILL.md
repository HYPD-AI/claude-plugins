---
name: hypd-get-started
description: Help someone new to HYPD for Google Merchant Center connect a shop and run a first feed check. Use when the user has just added the plugin, asks how to get started or what it can do, or has no Merchant Center shop connected yet. A concrete Merchant Center question goes straight to that task instead.
---

# Get started with HYPD for Google Merchant Center

HYPD for Google Merchant Center reads the user's connected shops: products and their approval status, item and account issues, Shopping performance, price benchmarks, competitor visibility and Google Ads links. It is read-only.

## Show the steps

A new user has two steps: connect Merchant Center and select a shop, then run a first check of the product feed. `hypd_show_getting_started` shows them and returns how many are done.

- Where Claude renders MCP Apps, the steps appear as a widget with a button each. Say in one sentence that the steps are shown above, and let the user click.
- Elsewhere the result holds only `done_count` and `step_count`. Name the steps yourself and say which one is open. With one of two done, it is the feed check.
- If the HYPD connector isn't connected yet, tell the user to connect it from this plugin's **Connectors** tab and sign in with their HYPD account.

An empty `merchant_list_shops` means Merchant Center isn't connected in HYPD or no shop is selected. The user connects it on the Ad Platforms page in the HYPD app, with the Google account that has access to the shop, and selects the shops there. A `plan_notice` means the user's plan holds back some shops. Pass on what it says.

## When the user already knows what they want

If the user names a task, such as a feed audit, a disapproved product or a price comparison, use the matching skill instead of showing the steps. Answer questions about HYPD itself (accounts, plans, privacy) from `hypd_search_help` and cite the article.
