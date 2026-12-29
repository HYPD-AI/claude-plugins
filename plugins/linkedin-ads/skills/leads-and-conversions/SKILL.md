---
name: leads-and-conversions
description: Check LinkedIn lead gen forms and website conversions. Follows leads from form open to qualified lead, splits conversions into after a click and after a view, and shows which conversions record. Use when the user asks about lead quality, form completion, cost per lead, or whether LinkedIn conversions are real.
---

# Leads and conversions

Campaign Manager says campaign and ad set where the tools say campaign group and campaign. Write the report in Campaign Manager's words.

1. Call `li_list_ad_accounts` and copy the ad account's `account_id` and currency. If several match, ask which one.
2. Take the last 90 full days, unless the user names a window.
3. Call `li_analytics` with pivot `CAMPAIGN` and the fields of both parts below, plus spend and landing page clicks.
4. Follow the part that has numbers. If neither has any, check `objectiveType` on the ad sets with `li_get_campaigns`: an ad set for awareness or visits brings no form leads.

Call the tools one after another. LinkedIn throttles parallel reads.

## Lead forms

Read `oneClickLeadFormOpens`, `oneClickLeads`, `validWorkEmailLeads` and `qualifiedLeads`.

- Completion is leads divided by form opens. Low against the user's other ad sets points to the form: too many fields, or an offer that differs from the ad.
- The share of leads with a work email is a first sign of quality.
- `qualifiedLeads` counts what the advertiser sends back to LinkedIn. A 0 mostly means nobody sends it. Ask before calling the leads poor.
- Give cost per lead, and cost per work email lead beside it. The cheaper ad set often loses on the second.

## Website conversions

1. Read `externalWebsiteConversions`, `externalWebsitePostClickConversions`, `externalWebsitePostViewConversions` and `conversionValueInLocalCurrency`.
2. Call `li_analytics` with pivot `CONVERSION` to split them by conversion. The tools return its number, not its name. Ask the user to match the numbers in Campaign Manager.
3. For a trend, use `MONTHLY`.

- A conversion after a view means the member saw the ad and converted later without a click. When most are of this kind, give the cost per conversion both ways.
- LinkedIn credits a conversion to every ad set that reached the member, unless the conversion is set to the last ad set only. The sum over ad sets can be higher than the number of real conversions.
- Conversions count in the period they happen, so they can appear after the ads stopped.
- LinkedIn counts more than GA4 for the same reasons. The two are not meant to match.
- Landing page clicks and no conversion at all, over weeks, points to tracking. The tools can't see the Insight Tag, the conversion settings or the attribution window. Send the user to the conversion tracking page in Campaign Manager.

## Report

The funnel per ad set in one table, from spend to the last step that has numbers, with the cost at each step. Then what limits it: the ad, the form, the page or the tracking, with the evidence. State the counts. Two conversions carry no conclusion.

The tools return numbers only. The leads themselves, with names and emails, stay in Campaign Manager.
