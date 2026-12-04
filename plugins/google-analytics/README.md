# GA4 Reports by HYPD for Google Analytics

Analyze your Google Analytics 4 data in plain language with Claude. Connect a property, then ask for a traffic report, why traffic or conversions changed, which campaigns and channels convert, which landing pages work, which products sell, where a funnel loses users, or what is happening on the site right now.

## What it does

- **Traffic reports**: weekly or monthly sessions, users, engagement, conversions and revenue by channel, against the period before.
- **Traffic change diagnosis**: sizes a drop or spike and finds the channels, landing pages, devices or countries behind it.
- **Tracking health checks**: Unassigned and (not set) traffic, key events, gaps in the data, unexpected hostnames and the Google Ads link.
- **Campaign performance**: sessions, conversions and revenue by campaign and source/medium, and how first-touch channels relate to converting sessions.
- **Landing page analysis**: entry pages by engagement rate, conversions and revenue.
- **E-commerce product performance**: views, add-to-carts, purchases and item revenue per product.
- **Funnel analysis**: completion and abandonment per step of a journey you describe.
- **Realtime checks**: active users and events in the last 30 minutes, for a launch or to see whether an event arrives.

## Use it

In Claude Code: `/plugin marketplace add HYPD-AI/claude-plugins`, then `/plugin install hypd-google-analytics@hypd`. In claude.ai, Cowork or the desktop app, add it from **Plugins**.

1. Install the plugin, then connect **HYPD for Google Analytics** from the plugin's **Connectors** tab and sign in with your HYPD account.
2. Connect Google Analytics in HYPD and select the properties Claude may read.
3. Ask, for example: "Give me a traffic report for last month", "Which campaigns drove the most revenue in the last 30 days?" or "Build a funnel from product view to purchase".

## Data

The plugin's skills are instructions only. Your GA4 data is read through HYPD's MCP server at `googleanalytics.hypd.ai`, using the access you grant when you connect. HYPD is read-only: it can't change your property, events, key events, audiences or settings. The reports hold no ad spend and no ROAS. See the [privacy policy](https://www.hypd.ai/privacy).

HYPD AI is an independent product and is not affiliated with or endorsed by Google. Google Analytics is a trademark of Google LLC.
