---
name: performance-report
description: Report LinkedIn Ads performance for a week, a month or any date range, by campaign, ad set or ad, against the period before. Use when the user asks how their LinkedIn ads performed, for a weekly or monthly report, or for a number such as spend, CPC, cost per lead or reach.
---

# Performance report

Campaign Manager says campaign and ad set where the tools say campaign group and campaign. Write the report in Campaign Manager's words.

1. Call `li_list_ad_accounts` and copy the ad account's `account_id` and currency. If several match, ask which one.
2. Pick the window. Use full days in UTC, and an equally long period right before it for the comparison.
3. Call `li_analytics` once per period with pivot `ACCOUNT` for the totals, then once per period with `CAMPAIGN_GROUP`, or `CAMPAIGN` when the user thinks in ad sets.
4. Name the ids with `li_get_campaign_groups` or `li_get_campaigns`. For a handful of ids, `li_get_object` is smaller. `objectiveType` on the ad set says what it was built for.
5. Go deeper only where the user asks or one part moved the total: pivot `CREATIVE` for ads, `PLACEMENT_NAME` for LinkedIn against the Audience Network, the `audience-breakdown` skill for people.
6. For a trend, set `time_granularity` to `DAILY` or `MONTHLY`. There is one row per entity and day, sorted by impressions, so raise `limit`, filter to the entities that matter, and sort by date yourself.

Call the tools one after another. LinkedIn throttles parallel reads.

## Which number is the result

Judge each ad set by its objective:

| `objectiveType` | Result | Field |
| --- | --- | --- |
| Lead generation | Leads | `oneClickLeads` |
| Website conversion | Conversions | `externalWebsiteConversions` |
| Website visit | Landing page clicks | `landingPageClicks` |
| Brand awareness | Members reached | `approximateMemberReach` |
| Engagement | Engagements | `totalEngagements` |
| Video view | Video views | `videoViews` |
| Job applicant | Apply clicks | `jobApplyClicks` |

- `clicks` counts every chargeable click, such as one on the company page. It is often several times `landingPageClicks`. Name the one you use, and give cost per landing page click when the user asks about traffic.
- `externalWebsiteConversions` adds conversions after a click and after a view. Show the split from `externalWebsitePostClickConversions` and `externalWebsitePostViewConversions`.
- A conversion counts in the period it happens, which can be weeks after the ad was seen. A month without spend can show conversions, and spend at the end of the window may still bring some.
- `approximateMemberReach` needs a window of 92 days or less, and counts people, so it doesn't add up across rows. Frequency is impressions divided by reach.
- A window that starts more than six months ago is rounded to whole months. Use whole months then.

## Report

Lead with the ad account's spend, impressions, landing page clicks, results and cost per result. Then the change against the period before, in absolute numbers and percent. Then a table per campaign or ad set, most spend first, with its objective. Name the two or three that moved the total.

Compute rates from the sums. Keep ad sets with different objectives in separate comparisons, because a brand awareness ad set has no leads to lose.
