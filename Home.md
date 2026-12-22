# Google Ads Skills for Claude

**Teach Claude how to analyze, audit, optimize, and manage Google Ads accounts.**

Google Ads Skills is a collection of [Anthropic Agent Skills](https://github.com/anthropics/skills) that give Claude deep expertise in pay-per-click advertising through Google Ads. Whether you're running a small business account or managing an enterprise MCC with dozens of sub-accounts, these skills turn Claude into a knowledgeable PPC specialist.

---

## What's Inside

| Skill | Purpose | Requires API? |
|---|---|---|
| [**google-ads-analysis**](google-ads-analysis) | Campaign performance reporting, GAQL query patterns, anomaly detection, wasted spend identification | Yes (via MCP) |
| [**google-ads-audit**](google-ads-audit) | Structured 7-dimension account audit with severity ratings and 30/60/90-day action plans | Yes (via MCP) |
| [**google-ads-write**](google-ads-write) | Safe write operations using the Confirm-Execute-Postcheck (CEP) protocol | Yes (via MCP) |
| [**google-ads-math**](google-ads-math) | PPC math — CPA, ROAS, budget projections, impression share opportunity, break-even analysis | **No** |
| [**google-ads-mcp**](google-ads-mcp) | MCP server configuration for live Google Ads API access | Setup guide |

## Quick Navigation

### Getting Started
- **[Getting Started](Getting-Started)** — Installation for Claude Code, Claude.ai, and the API
- **[Architecture](Architecture)** — How skills work together and data flow

### Skill Guides
- **[Analysis](google-ads-analysis)** — Performance reporting and anomaly detection
- **[Audit](google-ads-audit)** — 7-dimension account health assessment
- **[Write Operations](google-ads-write)** — Safe mutations with CEP protocol
- **[Math & Forecasting](google-ads-math)** — PPC calculations (no API needed)
- **[MCP Server](google-ads-mcp)** — Live API setup and configuration

### Reference
- **[Security & Safety](Security)** — Write safety protocols, rate limiting, error handling
- **[FAQ](FAQ)** — Common questions and troubleshooting
- **[Ecosystem](Ecosystem)** — Related projects and integrations

---

## Plugin Bundles

Three pre-configured bundles for different use cases:

| Bundle | Skills | Best For |
|---|---|---|
| `google-ads-full` | All 5 skills | Full account management |
| `google-ads-readonly` | analysis, audit, math | Reporting and analysis only |
| `google-ads-mcp-only` | mcp | Just connecting the API |

Install in Claude Code:

```
/plugin marketplace add itallstartedwithaidea/google-ads-skills
/plugin install google-ads-full@google-ads-skills
```

---

## Who This Is For

- **PPC managers** who want Claude to pull reports, flag anomalies, and suggest optimizations
- **Agency teams** managing multiple client accounts through an MCC
- **Business owners** who run their own Google Ads but want expert-level analysis
- **Developers** building AI-powered advertising tools on top of Claude

## License

Apache 2.0 — free for commercial use, modification, and distribution.

## Use Buddy without any setup

**[Buddy by Ahmeego](https://ahmeego.com)** is our hosted Google Ads agent. No API keys needed.

- **Inside Claude, Cursor or Gemini CLI:** add the connector `https://mcp.ahmeego.com/mcp` and sign in with Google ([setup guide](https://ahmeego.com/docs/mcp/))
- **On the web:** [ahmeego.com](https://ahmeego.com)
- **On your phone:** [iPhone and Android](https://ahmeego.com/apps/)

Buddy reads Google Ads, Analytics and Search Console, and shows you every change before it is made.
