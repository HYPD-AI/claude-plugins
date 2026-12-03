# HYPD plugins for Claude

Plugins that let Claude analyze your marketing data through HYPD's MCP servers. Each folder under `plugins/` is its own plugin and its own listing in Anthropic's directory.

| Plugin | Folder | MCP server |
| --- | --- | --- |
| HYPD for Google Search Console | `plugins/search-console` | `searchconsole.hypd.ai/mcp/claude` |
| Keyword Research by HYPD AI | `plugins/keyword-research` | `keywordresearch.hypd.ai/mcp` |

## Install

In claude.ai or the Claude desktop app: **Plugins > Add > Add marketplace**, enter `HYPD-AI/claude-plugins`, then install the plugin you want.

In Claude Code:

```
/plugin marketplace add HYPD-AI/claude-plugins
/plugin install hypd-search-console@hypd
```

## Releasing

Raise `version` in the plugin's `.claude-plugin/plugin.json` and in `.claude-plugin/marketplace.json` on every change. The directory picks up new commits on `main`, scans them, and an Anthropic reviewer publishes each version.

Workflows live at the repo root, outside the plugin folders. The directory scans each plugin folder, and its policy check flags install-then-run steps as download-and-execute.
