# HYPD plugins for Claude

Plugins that let Claude analyze your marketing data through HYPD's MCP servers. Each folder under `plugins/` is its own plugin and its own listing in Anthropic's directory.

| Plugin | Folder | MCP server |
| --- | --- | --- |
| SEO Reports by HYPD for Google Search Console | `plugins/search-console` | `searchconsole.hypd.ai/mcp/claude` |
| Keyword Research by HYPD AI | `plugins/keyword-research` | `keywordresearch.hypd.ai/mcp/claude` |
| GA4 Reports by HYPD for Google Analytics | `plugins/google-analytics` | `googleanalytics.hypd.ai/mcp/claude` |
| GTM Audits by HYPD for Google Tag Manager | `plugins/google-tag-manager` | `tagmanager.hypd.ai/mcp/claude` |
| Google Ads Audit & Management by HYPD | `plugins/google-ads` | `googleads.hypd.ai/mcp/claude` |
| Meta Ads Audit & Management by HYPD for Facebook & Instagram Ads | `plugins/meta-ads` | `facebookads.hypd.ai/mcp/claude` |
| SEO & GEO by HYPD: AI Visibility, Keywords, Competitors & Page Audits | `plugins/seo-geo` | `seo.hypd.ai/mcp/claude` |
| Google Merchant Center & Shopping Feed Audit by HYPD | `plugins/merchant-center` | `merchantcenter.hypd.ai/mcp/claude` |
| Microsoft Ads Audit & Management by HYPD for Bing Ads | `plugins/microsoft-ads` | `microsoftads.hypd.ai/mcp/claude` |
| LinkedIn Ads Audit & Reports by HYPD for Campaign Manager | `plugins/linkedin-ads` | `linkedinads.hypd.ai/mcp/claude` |

## Install

In claude.ai or the Claude desktop app: **Plugins > Add > Add marketplace**, enter `HYPD-AI/claude-plugins`, then install the plugin you want.

In Claude Code:

```
/plugin marketplace add HYPD-AI/claude-plugins
/plugin install hypd-search-console@hypd
```

## Releasing

Develop on `main`. The directory tracks one branch per plugin, `release/search-console`, `release/keyword-research`, `release/google-analytics`, `release/google-tag-manager`, `release/google-ads`, `release/meta-ads`, `release/seo-geo`, `release/merchant-center`, `release/microsoft-ads` and `release/linkedin-ads`, not `main`. To release, fast-forward the plugin's release branch to a commit on `main`. The directory scans the new commit, and an Anthropic reviewer publishes each version.

Raise `version` in the plugin's `.claude-plugin/plugin.json` and in `.claude-plugin/marketplace.json` on every change after a version is published.

Every release needs a tag. Tag the released commit `<plugin folder>/v<version>`, for example `google-ads/v1.0.2`, and push the tag together with the release branch:

```
git push origin <commit>:release/<plugin folder>
git tag <plugin folder>/v<version> <commit>
git push origin <plugin folder>/v<version>
```

A release without its tag is not done.

Workflows live at the repo root, outside the plugin folders. The directory scans each plugin folder, and its policy check flags install-then-run steps as download-and-execute.
