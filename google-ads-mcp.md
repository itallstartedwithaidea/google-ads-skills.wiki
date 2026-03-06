# google-ads-mcp

**MCP server configuration for live Google Ads API access.**

---

## Overview

The MCP skill teaches Claude how to set up and troubleshoot the [google-ads-mcp](https://github.com/itallstartedwithaidea/google-ads-mcp) server. This server connects Claude (via Model Context Protocol) to the Google Ads API, enabling live data queries and account mutations.

## When This Skill Activates

Claude loads this skill when you want to:

- Connect Claude to your Google Ads account
- Set up the MCP server
- Configure API credentials
- Troubleshoot connection errors
- Understand the available MCP tools

## Architecture

```
┌──────────┐     MCP (stdio)     ┌───────────────┐     REST     ┌──────────────────┐
│  Claude   │ ◄────────────────► │ google-ads-mcp │ ◄──────────► │ Google Ads API v22│
│ (Client)  │                    │ (Python)       │              │                  │
└──────────┘                     └───────────────┘              └──────────────────┘
```

Claude sends tool calls to the MCP server, which translates them into Google Ads API requests and returns structured results.

## Available Tools (29)

### Read Tools (9)

| Tool | Description |
|---|---|
| `list_accessible_customers` | List all customer accounts accessible with current credentials |
| `list_accounts` | List accounts under an MCC with budget, status, and descriptive name |
| `execute_gaql` | Run custom GAQL queries against any accessible account |
| `get_campaign_performance` | Campaign metrics with configurable date range |
| `get_keyword_performance` | Keyword metrics including quality score, match type, and status |
| `get_search_terms` | Search term report with cost, conversions, and wasted spend flagging |
| `get_ad_performance` | Ad creative performance with RSA headline/description data |
| `get_account_budget_summary` | Budget utilization analysis across all campaigns |
| `generate_keyword_ideas` | Keyword Planner data — search volume, CPC estimates, competition |

### Audit Tools (7)

| Tool | Description |
|---|---|
| `get_auction_insights` | Competitive auction data — overlap rate, outranking share |
| `get_change_history` | Recent account changes with who/what/when |
| `get_device_performance` | Performance breakdown by device type (mobile, desktop, tablet) |
| `get_geo_performance` | Performance by geographic location |
| `get_recommendations` | Google's optimization suggestions with estimated impact |
| `get_pmax_performance` | Performance Max campaign data including asset groups |
| `get_impression_share` | Search impression share and lost opportunity (budget + rank) |

### Write Tools (11)

| Tool | Description | Default |
|---|---|---|
| `update_campaign_budget` | Change daily budget | Dry-run |
| `update_campaign_status` | Pause or enable a campaign | Dry-run |
| `update_ad_group_status` | Pause or enable an ad group | Dry-run |
| `update_keyword_bid` | Change keyword CPC bid | Dry-run |
| `add_keywords` | Add keywords to an ad group | Dry-run |
| `add_negative_keywords` | Add negative keywords to a campaign | Dry-run |
| `remove_negative_keyword` | Remove a negative keyword | Dry-run |
| `create_campaign` | Create a new campaign (always paused) | Dry-run |
| `create_ad_group` | Create a new ad group | Dry-run |
| `switch_bidding_strategy` | Change campaign bidding strategy | Dry-run |
| `generic_mutate` | Raw Google Ads API mutation | Dry-run |

All write tools default to `confirm=False` (dry-run preview). Pass `confirm=True` only after reviewing the preview.

### Documentation Tools (2)

| Tool | Description |
|---|---|
| `get_gaql_reference` | GAQL syntax guide, available resources, and field reference |
| `get_workflow_guide` | Step-by-step workflow instructions for common tasks |

## Setup

### Install

```bash
pip install git+https://github.com/itallstartedwithaidea/google-ads-mcp.git
```

### Credentials

You need 5 values:

| Value | Where to Get It |
|---|---|
| **Developer Token** | ads.google.com → Tools & Settings → API Center |
| **Client ID** | console.cloud.google.com → APIs & Services → Credentials → OAuth 2.0 Client ID |
| **Client Secret** | Same page as Client ID |
| **Refresh Token** | OAuth Playground (`https://developers.google.com/oauthplayground/`) or the `google-ads` Python auth helper |
| **Login Customer ID** | Your MCC account ID — the number at the top of the Google Ads UI (format: `123-456-7890`, stored without hyphens) |

### Claude Code Configuration

Create `.mcp.json` in your project root:

```json
{
  "mcpServers": {
    "google-ads": {
      "type": "stdio",
      "command": "python",
      "args": ["-m", "ads_mcp.server"],
      "env": {
        "GOOGLE_ADS_CREDENTIALS": "${GOOGLE_ADS_CREDENTIALS}",
        "GOOGLE_ADS_LOGIN_CUSTOMER_ID": "${GOOGLE_ADS_LOGIN_CUSTOMER_ID}"
      }
    }
  }
}
```

### Claude Desktop Configuration

Add to `claude_desktop_config.json` (usually `~/.config/claude/claude_desktop_config.json` on Linux or `~/Library/Application Support/Claude/claude_desktop_config.json` on macOS):

```json
{
  "mcpServers": {
    "google-ads": {
      "command": "python",
      "args": ["-m", "ads_mcp.server"],
      "env": {
        "GOOGLE_ADS_CREDENTIALS": "/path/to/google-ads.yaml",
        "GOOGLE_ADS_LOGIN_CUSTOMER_ID": "1234567890"
      }
    }
  }
}
```

### Environment Variables

If you prefer env vars over a YAML file:

```bash
export GOOGLE_ADS_DEVELOPER_TOKEN=your-token
export GOOGLE_ADS_CLIENT_ID=your-client-id
export GOOGLE_ADS_CLIENT_SECRET=your-client-secret
export GOOGLE_ADS_REFRESH_TOKEN=your-refresh-token
export GOOGLE_ADS_LOGIN_CUSTOMER_ID=1234567890
```

## Troubleshooting

| Error | Cause | Fix |
|---|---|---|
| `UNAUTHENTICATED` | Refresh token expired | Regenerate at OAuth Playground |
| `PERMISSION_DENIED` | Account not linked to MCC | Add account to your MCC at ads.google.com |
| `DEVELOPER_TOKEN_NOT_APPROVED` | Test account limits | Apply for Basic Access at ads.google.com → API Center |
| `QUERY_ERROR` | Invalid GAQL syntax | Check field names against the [GAQL reference](https://developers.google.com/google-ads/api/fields/v22/overview) |
| Rate limit hit | Too many requests | Basic Access: 15K ops/day, 4 req/sec. Use LIMIT and filters. |
| `ModuleNotFoundError` | MCP server not installed | `pip install git+https://github.com/itallstartedwithaidea/google-ads-mcp.git` |
| MCP timeout | Server startup slow | Ensure Python 3.10+ is on your PATH |

## Verification

After setup, ask Claude:

> "List my accessible Google Ads accounts"

Expected: a table of account names, IDs, and statuses. If this works, your connection is live.

---

← [Math & Forecasting](google‐ads‐math) | [Architecture →](Architecture)
