---
name: targeting-and-audience-size
description: Size a LinkedIn audience and review targeting. Counts the members a mix of job titles, seniorities, skills, industries, companies and locations reaches, and puts an ad set's targeting into plain words. Use when the user plans a LinkedIn audience, asks how many people they could reach, or what an ad set targets.
---

# Targeting and audience size

Campaign Manager says campaign and ad set where the tools say campaign group and campaign. Write the answer in Campaign Manager's words.

Call `li_list_ad_accounts` first and copy the `account_id`. A count needs one, even for an audience that isn't used yet. Call the tools one after another. LinkedIn throttles parallel reads.

## Size a new audience

1. Turn the user's words into facets: job titles or job function with seniority, skills, industries, company sizes, companies, locations. Ask for the location if it is missing.
2. Look up every value with `li_search_targeting`. When a search returns several close matches, pick the ones that fit and say which you took.
3. Call `li_audience_count` with one clause per facet. People must match every clause, and any value inside a clause.
4. Count the variants that help the user decide: without the narrowest clause, with one more seniority, with an exclusion. Change one thing at a time.

The sizing is done when the user has a count for the audience they asked for and for at least one alternative, each with the values used.

## Review an ad set

1. Find the ad set with `li_get_campaigns` and read its `targetingCriteria`. In `include`, every entry under `and` must match. Everything under `exclude` is left out.
2. Name all URNs with one `li_search_targeting` call and `urns`.
3. Rebuild the targeting in `li_audience_count`, one clause per entry under `and`, plus the exclusions. An entry that holds several facets means any of them, which a clause can't say. Name what you simplified.
4. Check `audienceExpansionEnabled`. When it is on, the ad set reaches more people than the count.

## Reading the numbers

- 0 means fewer than 300 members or a value LinkedIn doesn't know. An ad set needs at least 300 to run.
- The count is everyone who matches, not who will see the ads. For an ad set that has run, `audiencePenetration` from `li_analytics` is the share it reached, for a window of 92 days or less.
- Job titles are narrow, because LinkedIn knows many spellings and members write their own. Job function with seniority reaches more of the same people. Count both.
- Skills and interests are broad. They need a second clause.
- Every added clause shrinks the audience. If the count falls under what the budget needs, drop the clause that cuts most.

## Report

A table with each audience in plain words, its count and what changed from the one before. Then the recommendation with its reason. These tools only read, so end with the list of values the user enters in the ad set in Campaign Manager.
