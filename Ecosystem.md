# Ecosystem & Related Projects

**The full suite of Google Ads AI tools and how they connect.**

---

## The Google Ads AI Ecosystem

These skills are part of a larger ecosystem of open-source tools for managing Google Ads with AI. Each project serves a different platform and use case, but they share the same Google Ads expertise and safety protocols.

## Projects

### Google Ads Skills for Claude

| | |
|---|---|
| **Repo** | [itallstartedwithaidea/google-ads-skills](https://github.com/itallstartedwithaidea/google-ads-skills) |
| **Platform** | Claude Code, Claude.ai, Claude API |
| **Type** | Anthropic Agent Skills |
| **Skills** | 5 (analysis, audit, write, math, MCP) |
| **License** | Apache 2.0 |

The skills repo you're reading about now. Pure instruction files — no server-side code. Teaches Claude how to work with Google Ads data.

---

### Google Ads MCP Server

| | |
|---|---|
| **Repo** | [itallstartedwithaidea/google-ads-mcp](https://github.com/itallstartedwithaidea/google-ads-mcp) |
| **Platform** | Any MCP client (Claude, Cursor, Windsurf, OpenAI Agents SDK, etc.) |
| **Type** | Python MCP Server |
| **Tools** | 29 (9 read, 7 audit, 11 write, 2 docs) |
| **License** | MIT |

The data layer. A Python server that connects any MCP-compatible AI to the Google Ads API. All write tools use dry-run by default with explicit `confirm=True` required.

**Use when:** You need live Google Ads data in any AI tool that supports MCP.

---

### Google Ads API Agent

| | |
|---|---|
| **Repo** | [itallstartedwithaidea/google-ads-api-agent](https://github.com/itallstartedwithaidea/google-ads-api-agent) |
| **Platform** | Python / FastAPI |
| **Type** | Standalone AI Agent |
| **Tools** | 28 custom tools, 6 sub-agents |
| **License** | MIT |

A complete Python agent with a ReAct reasoning loop. Deployable as a FastAPI REST API or used as a Python library. Includes multi-provider AI support (Claude, GPT, Gemini).

**Use when:** You're building a custom application and need a Python agent.

---

### Google Ads Gemini Extension

| | |
|---|---|
| **Repo** | [itallstartedwithaidea/google-ads-gemini-extension](https://github.com/itallstartedwithaidea/google-ads-gemini-extension) |
| **Platform** | Google Gemini CLI |
| **Type** | Gemini CLI Extension |
| **Tools** | 22 MCP tools + skills + commands + hooks + themes |
| **License** | MIT |

A full Gemini CLI extension with an integrated Node.js MCP server, custom commands (`/google-ads:analyze`, `/google-ads:audit`, `/google-ads:optimize`), policy enforcement, audit logging hooks, and custom themes.

**Use when:** You use the Gemini CLI and want Google Ads management built in.

---

### Buddy (googleadsagent.ai)

| | |
|---|---|
| **URL** | [googleadsagent.ai](https://googleadsagent.ai) |
| **Platform** | Cloudflare (Workers, Durable Objects, KV, D1, R2, Vectorize) |
| **Type** | Production SaaS |
| **Features** | Semantic memory, encrypted BYOK, real-time WebSocket, monitoring, billing, multi-provider AI |

The production system. A full-featured Google Ads management platform built on Cloudflare's edge network. Includes everything from the other projects plus persistent state, semantic memory, outcome tracking, and automated monitoring.

**Use when:** You want a fully managed solution without setting up your own infrastructure.

---

## How They Connect

```
┌─────────────────────────────────────────────────────────────┐
│                    User's Google Ads Account                │
│                    (Google Ads API v22)                      │
└───────────┬────────────────┬────────────────┬──────────────┘
            │                │                │
            ▼                ▼                ▼
   ┌────────────────┐ ┌──────────────┐ ┌──────────────────┐
   │ google-ads-mcp │ │ api-agent    │ │ gemini-extension │
   │ (Python, 29    │ │ (Python,     │ │ (Node.js, 22     │
   │  MCP tools)    │ │  FastAPI)    │ │  MCP tools)      │
   └───────┬────────┘ └──────┬───────┘ └────────┬─────────┘
           │                 │                   │
           ▼                 │                   ▼
   ┌────────────────┐        │          ┌──────────────────┐
   │ google-ads-    │        │          │ Gemini CLI       │
   │ skills         │        │          │                  │
   │ (SKILL.md      │        │          └──────────────────┘
   │  instructions) │        │
   └───────┬────────┘        │
           │                 │
           ▼                 ▼
   ┌────────────────┐ ┌──────────────┐
   │ Claude Code    │ │ Custom apps  │
   │ Claude.ai      │ │ REST API     │
   │ Claude API     │ │ Python lib   │
   └────────────────┘ └──────────────┘
                             │
                             ▼
                    ┌──────────────────┐
                    │ Buddy            │
                    │ (Cloudflare prod)│
                    │ googleadsagent.ai│
                    └──────────────────┘
```

## Feature Comparison

| Feature | Skills | MCP Server | API Agent | Gemini Ext | Buddy |
|---|---|---|---|---|---|
| Read campaigns | ✓ | ✓ | ✓ | ✓ | ✓ |
| Write operations | ✓ | ✓ | ✓ | ✓ | ✓ |
| CEP safety protocol | ✓ | ✓ (dry-run) | ✓ | ✓ | ✓ |
| PPC math | ✓ | - | ✓ | ✓ | ✓ |
| Anomaly detection | ✓ | - | ✓ | ✓ | ✓ |
| Account audit | ✓ | - | ✓ | ✓ | ✓ |
| Rate limiting | - | ✓ | ✓ | ✓ | ✓ |
| Error sanitization | - | ✓ | ✓ | ✓ | ✓ |
| Audit logging | - | - | - | ✓ | ✓ |
| Semantic memory | - | - | - | - | ✓ |
| Encrypted key storage | - | - | - | - | ✓ |
| Multi-provider AI | - | - | ✓ | - | ✓ |
| Persistent state | - | - | - | - | ✓ |
| Monitoring & alerts | - | - | - | - | ✓ |
| Billing/subscription | - | - | - | - | ✓ |

## GitHub Topics

All repositories share common topics for discoverability:

`anthropic` · `claude` · `agent-skills` · `google-ads` · `ppc` · `mcp`

Search GitHub for [`topic:google-ads topic:agent-skills`](https://github.com/topics/agent-skills?q=google-ads) to find them all.

## Contributing

Contributions welcome across all projects:

- **Skills**: New skill ideas, improved GAQL patterns, better prompts
- **MCP Server**: New tools, Python client improvements
- **API Agent**: Sub-agent enhancements, new API actions
- **Gemini Extension**: New commands, skill improvements, theme designs
- **Buddy**: Performance optimizations, new features

Open an issue or PR on the relevant repository.

---

← [FAQ](FAQ) | [Home →](Home)
