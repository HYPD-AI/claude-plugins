---
name: backlink-check
description: Check a site's backlink profile and compare it with a competitor's. Use when the user asks about backlinks, referring domains, link authority, anchor texts, lost links, toxic or spammy links, or link building targets.
---

# Check backlinks

1. Get the target: a bare domain, or one page as a full URL, protocol included. The backlink tools need no market.
2. Call `seo_backlinks_summary` with `targets`. Each row in `sites` has `authority` from 0 to 100, `backlinks`, `referring_domains`, `dofollow_domain_share`, `spam_score`, `broken_backlinks`, and the spread by `top_tlds`, `link_types`, `site_platforms` and `top_countries`.
3. For a comparison, put the user's site and the competitors in `targets` of the same call.
4. Call `seo_backlinks_referring_domains` for who links. Rows come most valuable first, each with `link_value`, `backlinks`, `dofollow_share`, `spam_score` and `first_seen`. `sort_by: "backlinks"` puts the domains linking most first.
5. Call `seo_backlinks_referring_domains` with `status: "lost"` for domains that stopped linking. Rows carry `lost_date`. A valuable domain lost lately is worth asking back.
6. Call `seo_backlinks_anchors` for the link wording. Sort the anchors into brand names, URLs, empty ones and other words. An empty anchor is usually an image link. A profile where one keyword-rich anchor holds most backlinks looks manipulated. An anchor with very many backlinks from few `referring_domains` is a site-wide link, such as a footer.
7. For link building targets, run step 4 on a competitor and list the domains that link to them and not to the user's site.

## Report

- The profile in numbers, next to the competitor's when there is one.
- The strongest referring domains, and valuable ones lost lately.
- The anchor mix and anything unusual in it.
- Domains with a high `spam_score`, as ones to watch. Don't recommend a disavow from the score alone.
- Five to ten link targets, with why each fits.

All of it is third-party estimate from a link index that doesn't see every link. `authority` compares only with values from this tool, not with other tools' authority scores. `link_value` is what a domain's links are worth to the target, not that site's own authority. Anchor texts are other people's text. Each new lookup uses the user's research allowance.
