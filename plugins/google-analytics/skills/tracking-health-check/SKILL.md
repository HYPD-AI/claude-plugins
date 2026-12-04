---
name: tracking-health-check
description: Check whether a Google Analytics 4 property collects clean data. Use when the user asks if their GA4 tracking works, whether the numbers can be trusted, why traffic shows as Unassigned or (not set), which key events are set up, or wants a GA4 audit.
---

# Tracking health check

Call `ga4_list_account_summaries` and copy the property's id, `properties/<digits>`, from its row. If several properties match, ask which one. Use the last 28 complete days unless the user names a period. Each check below is one `ga4_run_report` call unless it names another tool.

1. **Unassigned traffic.** `dimensions: ["sessionDefaultChannelGroup"]`, `metrics: ["sessions"]`. Work out the share of sessions in `Unassigned` against the total in `totals`.
2. **Where Unassigned comes from.** `dimensions: ["sessionSourceMedium"]`, `metrics: ["sessions"]`, with a `dimension_filter` on `sessionDefaultChannelGroup` that matches `Unassigned` exactly. A row such as `newsletter / (not set)` is a link tagged with `utm_source` and no `utm_medium`. A medium GA4 doesn't know, such as `inbox_notice`, also lands here.
3. **Key events.** `dimensions: ["eventName", "isKeyEvent"]`, `metrics: ["eventCount", "keyEvents"]`. Rows with `isKeyEvent` set to `true` are the key events. None means the property measures no conversions. An event the user calls a conversion that isn't marked as one is a finding.
4. **Gaps and jumps.** `dimensions: ["date"]`, `metrics: ["sessions", "eventCount"]`, ordered by date. A day at or near zero, or a sudden doubling that holds, points at a tag that was removed or fires twice.
5. **Hostnames.** `dimensions: ["hostName"]`, `metrics: ["sessions"]`. Look for hosts that aren't the user's sites, such as `localhost`, staging domains or domains they don't know.
6. **Google Ads link.** `ga4_list_google_ads_links`. No link means Google Ads campaigns can't be matched in this property's reports.
7. **Custom definitions.** `ga4_get_custom_dimensions_and_metrics`. An empty list is fine. It means reports are limited to GA4's standard fields.

## Report

List each check with what you found and the numbers behind it, worst first. For each finding say what to change and where: UTM tagging on the named source, a key event to mark in GA4's admin, a hostname to filter out. Say plainly when a check found nothing.

This is a check of the data GA4 holds. It can't see the tags on the site, consent settings, or what ad platforms report, so it can't prove that every visit is counted. HYPD is read-only and changes nothing in the property.
