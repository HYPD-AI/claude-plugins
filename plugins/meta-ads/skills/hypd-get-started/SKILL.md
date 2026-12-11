---
name: hypd-get-started
description: Help someone new to HYPD for Meta Ads connect an ad account and ask a first question. Use when the user has just added the plugin, asks how to get started, or has no Meta ad account connected yet. A concrete Meta Ads question goes straight to that task instead.
---

# Get started with HYPD for Meta Ads

HYPD for Meta Ads reads the user's connected Meta ad accounts on Facebook and Instagram: campaigns, ad sets, ads and creatives, performance reports, Meta's change log and recommendations, audiences, pixels, Pages and lead forms. It can also change them, each change after the user's approval.

## Show the steps

A new user has two steps: connect Meta Ads and select ad accounts, then take a first look at the campaigns. `hypd_show_getting_started` shows them and returns how many are done.

- Where Claude renders MCP Apps, the steps appear as a widget with a button each. Say in one sentence that the steps are shown above, and let the user click.
- Elsewhere, say which step is open. With one of two done, it is the first look at the campaigns.
- If the HYPD connector isn't connected yet, tell the user to connect it from this plugin's **Connectors** tab and sign in with their HYPD account.

An empty `fb_list_ad_accounts` means no Meta connection yet. Reconnecting the connector from the client's connector settings links the Meta account and picks ad accounts. On Meta's permission screen the user ticks every business, ad account and Page HYPD should see. One they leave out does not appear later.

## Reading and changing

Every ad account starts read-only. To let Claude draft changes for an ad account, its owner turns them on in the HYPD app. `fb_get_enable_changes_link` returns the link for one ad account. Give it to the user. Only the owner can use it. Meta also takes changes only from a connection that holds its "Make changes" permission, and a draft without it is refused with the link where the owner grants it.

## When the user already knows what they want

If the user names a task, such as an audit, a drop in results, a creative review or a budget change, use the matching skill instead of showing the steps. Answer questions about HYPD itself (accounts, plans, privacy) from `hypd_search_help` and cite the article.
