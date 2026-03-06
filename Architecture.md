# Architecture

**How the skills work together and how data flows through the system.**

---

## Skill Loading

Claude loads skills dynamically based on the user's request. When you install a plugin bundle, Claude has access to all skills in that bundle but only activates the relevant ones per conversation turn.

```
User: "What's my campaign performance?"
        │
        ▼
┌─────────────────────┐
│  Claude evaluates    │
│  skill descriptions  │──── google-ads-analysis ✓ (matches "campaign performance")
│  in YAML frontmatter │──── google-ads-audit ✗
│                      │──── google-ads-write ✗
│                      │──── google-ads-math ✗ (no math requested)
│                      │──── google-ads-mcp ✗ (already configured)
└─────────────────────┘
        │
        ▼
  Claude follows the
  analysis SKILL.md
  instructions
```

Each `SKILL.md` has a `description` field in its YAML frontmatter that tells Claude when to activate:

```yaml
---
name: google-ads-analysis
description: >
  Google Ads campaign performance analysis using GAQL...
  Activate when the user asks about campaign performance,
  ad spend, ROAS, CPA, CTR, keyword metrics...
---
```

## Data Flow

### Read Operations

```
User asks question
       │
       ▼
┌──────────┐  skill instructions  ┌───────────────────┐
│  Claude   │ ────────────────►   │ Constructs GAQL    │
│           │                     │ from skill patterns │
│           │                     └───────────────────┘
│           │                              │
│           │                              ▼
│           │  MCP tool call       ┌───────────────┐   REST API    ┌──────────────┐
│           │ ──────────────────►  │ google-ads-mcp│ ───────────►  │ Google Ads   │
│           │                      │ (Python)      │ ◄───────────  │ API v22      │
│           │ ◄──────────────────  └───────────────┘              └──────────────┘
│           │  structured result
│           │
│           │  formats per skill instructions
│           │
       ▼
  Tables, anomaly flags,
  recommendations
```

### Write Operations

```
User: "Pause campaign X"
       │
       ▼
┌──────────┐  skill: google-ads-write
│  Claude   │  CEP Step 1: CONFIRM
│           │ ──────────────────────► Shows proposed change to user
│           │
│           │ ◄────────────────────── User says "confirm"
│           │
│           │  CEP Step 2: EXECUTE
│           │  MCP tool call         ┌───────────────┐
│           │ ─────────────────────► │ google-ads-mcp│
│           │  (confirm=True)        │ mutates via    │ ──► Google Ads API
│           │                        │ API            │ ◄──
│           │ ◄───────────────────── └───────────────┘
│           │
│           │  CEP Step 3: POST-CHECK
│           │  Verifies change via read query
│           │
       ▼
  Before/after comparison
  + rollback instructions
```

### Math Operations (Offline)

```
User: "Project my budget at $100/day"
       │
       ▼
┌──────────┐  skill: google-ads-math
│  Claude   │  (no MCP call needed)
│           │
│           │  Applies formulas:
│           │  Daily Clicks = Budget / CPC
│           │  Monthly = Daily × 30.4
│           │
       ▼
  Calculation table
  + sensitivity analysis
```

## Skill Composition

Multiple skills can activate in the same conversation:

```
User: "Audit my account and tell me how much I'd save by cutting wasted spend"
       │
       ├── google-ads-audit   (7-dimension audit)
       ├── google-ads-analysis (wasted spend report)
       └── google-ads-math   (savings calculation)
```

Claude blends the instructions from all relevant skills to produce a unified response.

## Plugin Bundles

```
google-ads-full (all 5)
├── google-ads-analysis
├── google-ads-audit
├── google-ads-write
├── google-ads-math
└── google-ads-mcp

google-ads-readonly (3)
├── google-ads-analysis
├── google-ads-audit
└── google-ads-math

google-ads-mcp-only (1)
└── google-ads-mcp
```

The `readonly` bundle deliberately excludes `google-ads-write` so Claude cannot make account changes — useful for analysts who should only read data.

## File Structure

```
google-ads-skills/
├── .claude-plugin/
│   └── marketplace.json       # Plugin registry (3 bundles)
├── skills/
│   ├── google-ads-analysis/
│   │   └── SKILL.md           # GAQL patterns, anomaly detection
│   ├── google-ads-audit/
│   │   └── SKILL.md           # 7-dimension audit framework
│   ├── google-ads-write/
│   │   └── SKILL.md           # CEP protocol, mutation safety
│   ├── google-ads-math/
│   │   └── SKILL.md           # PPC formulas, projections
│   └── google-ads-mcp/
│       └── SKILL.md           # MCP server setup guide
├── README.md
├── LICENSE                     # Apache 2.0
└── .gitignore
```

## Relationship to Other Projects

```
                    ┌─────────────────────────────────┐
                    │   google-ads-skills             │
                    │   (Anthropic Agent Skills)      │
                    │   Skills for Claude Code,       │
                    │   Claude.ai, Claude API         │
                    └──────────┬──────────────────────┘
                               │ references
                               ▼
┌─────────────────┐   ┌───────────────┐   ┌──────────────────────────┐
│ google-ads-mcp  │   │google-ads-api │   │google-ads-gemini-ext     │
│ (Python MCP     │   │-agent         │   │(Gemini CLI extension)    │
│  server, 29     │   │(Python agent  │   │                          │
│  tools)         │   │ + FastAPI)    │   │                          │
└────────┬────────┘   └───────┬───────┘   └──────────┬───────────────┘
         │                    │                       │
         └──────────┬─────────┘                       │
                    │                                 │
                    ▼                                 ▼
         ┌──────────────────┐              ┌──────────────────┐
         │ Google Ads API   │              │ Google Ads API    │
         │ v22              │              │ v22               │
         └──────────────────┘              └──────────────────┘
                    │
                    ▼
         ┌──────────────────┐
         │ googleadsagent.ai│
         │ (Buddy - prod    │
         │  on Cloudflare)  │
         └──────────────────┘
```

---

← [MCP Server](google‐ads‐mcp) | [Security →](Security)
