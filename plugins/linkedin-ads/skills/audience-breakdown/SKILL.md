---
name: audience-breakdown
description: Break LinkedIn Ads performance down by job title, job function, seniority, industry, company, company size, country or region. Use when the user asks who saw or clicked their LinkedIn ads, which companies they reach, or whether the budget goes to the right people.
---

# Audience breakdown

Campaign Manager says campaign and ad set where the tools say campaign group and campaign. Write the report in Campaign Manager's words.

1. Call `li_list_ad_accounts` and copy the ad account's `account_id` and currency. If several match, ask which one.
2. Pick the window, by default the last 90 full days. LinkedIn keeps this data for two years.
3. Call `li_analytics` with pivot `ACCOUNT` for the totals of the window. The breakdown can't give them.
4. Call `li_analytics` with one member pivot per call, such as `MEMBER_JOB_TITLE`, with impressions, clicks, landing page clicks, spend and leads. LinkedIn refuses a member pivot together with any other pivot. For one campaign or ad set, set `campaign_group_ids` or `campaign_ids` instead, and read its totals the same way.
5. Keep `time_granularity` at `ALL` or `MONTHLY`. By day, most groups fall under LinkedIn's minimum and vanish.
6. Name the URNs you report with `li_search_targeting` and `urns`, all in one call.
7. To compare with the plan, read the ad set's `targetingCriteria` with `li_get_object`. The breakdown shows who LinkedIn delivered to, the targeting who it was allowed to reach.

Call the tools one after another. LinkedIn throttles parallel reads.

## Reading the numbers

- Shares go against the totals from step 3. The rows don't add up to them. Members count in several job titles, industries or companies, which pushes the sum up, and LinkedIn leaves small groups out, which pulls it down.
- A 0 can mean fewer than three events, so read it as "hidden". With few conversions every group can show 0 although the ad account has some.
- Company rows often show 0 clicks and 0 spend throughout, because hardly any company reaches three clicks. Rank companies by impressions then, and leave out clicks and spend.
- Conversion value and reach don't exist for member pivots.
- Companies the user never targeted can appear: a member with two employers, a job change, a subsidiary, or audience expansion.
- The click rate of a group with 200 impressions is noise. Compare groups with a real share of the spend.

## Report

One table per breakdown, most spend first, about ten rows, with spend, share of spend, clicks, click rate, cost per click and leads. Name the groups that take much spend and don't fit the target, and the ones that click well and get little.

For companies, give the list the user can hand to sales, with impressions. It shows that people at a company saw the ads, not who they were.

To act on it, the `targeting-and-audience-size` skill sizes the audience with a group left out.
