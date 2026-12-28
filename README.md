# QueryAction plugin

<img src="assets/logo.svg" width="96" alt="QueryAction logo">

[QueryAction](https://queryaction.com) is an MCP server for site growth. This plugin connects your agent (Claude, Cursor, Grok Bot, and other plugin hosts) to the QueryAction remote MCP server so it can:

- Read **Google Search Console** and **Google Analytics 4** data for your sites
- Run **PageSpeed audits** and public page reads
- Do **keyword, backlink, competitor and AI-visibility research**
- Read a **weekly report** for each site
- Follow a **playbook** to choose the next move and how to measure it

## What's included

| Component | Path |
| --- | --- |
| Remote MCP server `queryaction` → `https://queryaction.com/mcp` (Streamable HTTP) | `.mcp.json` (Claude), `mcp.json` (other hosts) |
| Skill: `weekly-growth-review` | `skills/weekly-growth-review/SKILL.md` |
| Manifests | `.claude-plugin/plugin.json` (Claude), `.cursor-plugin/plugin.json` (Cursor), `plugin.json` (Agent Plugins) |

## Install

- **Claude Code, from a local clone:** `claude --plugin-dir ./queryaction-plugin`
- **Cursor / Grok Bot marketplace:** install "QueryAction" from the marketplace.
- **Cursor, from a local clone:** clone this repo into `~/.cursor/plugins/local/queryaction` and reload.
- **Any MCP client:** add `https://queryaction.com/mcp` as a remote (HTTP) MCP server named `queryaction`.
  - Claude Code: `claude mcp add --transport http --scope user queryaction https://queryaction.com/mcp`
  - Codex: `codex mcp add queryaction --url https://queryaction.com/mcp`

## Authentication

OAuth 2.1 with dynamic client registration. No API keys or environment variables. On first use your client opens a browser to sign in to QueryAction. Never paste a token or password into chat.

## Getting started

Ask your agent: "Connect QueryAction and tell me how example.com is doing on Google search." The agent calls `get_started` and `list_sites`, then offers to connect Search Console and GA4.

## Tools

- Setup: `get_started`, `list_sites`, `add_site`, `get_site`, `get_site_context`, `update_site_context`
- Google connections: `begin_gsc_connection`, `get_gsc_connection_status`, `begin_ga4_connection`, `get_ga4_connection_status`, `list_ga4_properties`, `confirm_ga4_connection`, `check_ga4_install`
- Data: `get_tracking_snapshot`, `get_ga4_tracking_snapshot`, `get_tracking_breakdown`, `get_weekly_report`, `request_gsc_collection`, `request_ga4_collection`
- Research: `request_pagespeed_audit`, `request_public_page_read`, `request_web_search`, `request_keyword_opportunities`, `request_competitor_keyword_gaps`, `request_competitor_comparison`, `request_backlink_research`, `request_backlink_opportunities`, `request_ai_visibility`, `get_research`, `list_research`, `get_opportunity`, `list_opportunities`, `get_evidence`
- Playbooks: `get_playbook`
- Remove or disconnect (you confirm in the browser): `begin_site_removal`, `get_site_removal_status`, `begin_connection_disconnect`, `get_connection_disconnect_status`
- Account and feedback: `get_account_usage`, `send_feedback`

## Data this plugin sends and reads

The plugin runs no local code. Your agent talks to `https://queryaction.com/mcp`, and QueryAction reads the Google data that you authorize. Research requests go to outside providers (DataForSEO and Google PageSpeed Insights) and use your plan's allowance.

## Pricing

7-day free trial, no credit card. Then the Founder plan, US$39/month. See [queryaction.com/pricing](https://queryaction.com/pricing).

## Privacy

[queryaction.com/privacy](https://queryaction.com/privacy)

## License

MIT
