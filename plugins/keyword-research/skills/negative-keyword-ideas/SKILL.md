---
name: negative-keyword-ideas
description: Suggest negative keywords for a Google Ads campaign by finding related searches with the wrong intent. Use when the user asks for negative keywords, wants to stop paying for irrelevant searches, or is setting up a new search campaign.
---

# Negative keyword ideas

1. Get what is advertised, the target country and language, and the campaign's main keywords.
2. Call `keyword_find_ideas` with the main keywords as seeds. If ideas were already fetched in this conversation, use that result instead of a new lookup.
3. Get further pages with `get_job_result` and the `job_id` from the answer, and flag searches whose intent doesn't match what the user sells, for example:
   - jobs and careers ("jobs", "salary", "hiring")
   - free or DIY ("free", "template", "how to make")
   - research or education ("what is", "course", "pdf") when the user sells a product
   - other locations, competitor brands, or products the user doesn't offer
4. Turn the flagged searches into negative keywords. Prefer single words or short phrases that block a whole intent ("jobs") over one negative per search.

## Present

A list of negative keywords grouped by reason, each with the match type to use (broad for single blocking words, phrase for multi-word ones) and two or three example searches it blocks, with their volume. Note any term that might block good traffic and needs the user's judgement. This plugin can't add negatives to an account; the user adds them in Google Ads.

This works from keyword ideas, not from the account's real search terms report. Say so if the user asks about searches they already paid for.
