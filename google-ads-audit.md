# google-ads-audit

**Structured 7-dimension account audit with severity ratings and a 30/60/90-day action plan.**

---

## Overview

The audit skill teaches Claude to conduct a comprehensive Google Ads account review across 7 dimensions. It systematically checks every aspect of account health, assigns severity ratings to findings, and delivers a prioritized action plan.

## When This Skill Activates

Claude loads this skill when you ask to:

- "Audit my Google Ads account"
- "Check for problems in my campaigns"
- "Find issues with my ads"
- "Review my account health"
- "What's wrong with my Google Ads?"
- "Run a comprehensive account assessment"

## The 7 Audit Dimensions

### 1. Account Structure

| Check | What Claude Looks For |
|---|---|
| Campaign naming | Consistent, descriptive naming conventions |
| Ad group themes | Single keyword ad groups vs broad themes |
| Campaign types | Coverage across Search, Display, PMax, Shopping, Video |
| Budget allocation | Budget aligned with performance |
| Entity status | Ratio of paused vs enabled campaigns/ad groups |

### 2. Conversion Tracking

| Check | What Claude Looks For |
|---|---|
| Tracking active | Are conversions being recorded? |
| Action types | Webpage, Phone Call, Import, etc. |
| Attribution model | Last-click, data-driven, etc. |
| Counting method | One vs many conversions per click |
| Value tracking | Is conversion value being captured? |

### 3. Keyword Strategy

| Check | What Claude Looks For |
|---|---|
| Match types | Distribution across Broad, Phrase, Exact |
| Quality Scores | % below 5 (problems) and % above 7 (strong) |
| Negative keywords | Campaign-level and shared list coverage |
| Search term relevance | High-spend terms with zero conversions |
| Keyword density | Keywords per ad group ratio |

### 4. Ad Creative

| Check | What Claude Looks For |
|---|---|
| RSA strength | Poor, Average, Good, Excellent distribution |
| Asset count | Min 3 headlines, 2 descriptions per RSA |
| Testing velocity | How recently were ads updated? |
| Extensions | Sitelinks, callouts, snippets, calls coverage |
| Landing pages | Diversity and relevance |

### 5. Bidding & Budget

| Check | What Claude Looks For |
|---|---|
| Strategy alignment | Is the bidding strategy right for the campaign goal? |
| Budget utilization | Campaigns hitting budget cap and losing impression share |
| Budget-to-ROAS | High budget campaigns with low return |
| Shared budgets | Properly configured? |
| Bid adjustments | Device, location, schedule modifiers |

### 6. Targeting

| Check | What Claude Looks For |
|---|---|
| Geographic targeting | Scope and location performance |
| Device variance | Mobile vs desktop CPA differences |
| Ad scheduling | Coverage by hour and day of week |
| Audiences | Remarketing, customer match, in-market usage |
| Placements | Exclusions for Display and Video |

### 7. Wasted Spend

| Check | What Claude Looks For |
|---|---|
| Search terms | Non-converting terms consuming budget |
| Total waste | Wasted spend as % of total spend |
| Low-QS keywords | Budget going to QS < 4 keywords |
| Geography | Underperforming regions |
| Display placements | Irrelevant or low-quality sites |

## Severity Framework

| Severity | Definition | Action Timeline |
|---|---|---|
| **Critical** | Immediate revenue impact or tracking failure | Fix today |
| **High** | Significant efficiency loss (> $500/month waste) | Fix this week |
| **Medium** | Optimization opportunity | Address this month |
| **Low** | Best practice recommendation | Backlog |

### Examples by Severity

**Critical:**
- No conversion tracking configured
- Zero conversions with > $1,000 spend in 30 days
- Broken landing page URLs

**High:**
- 20%+ of spend going to zero-conversion search terms
- Budget-capped campaigns that are top performers
- Keywords with QS < 3 consuming significant budget

**Medium:**
- Missing ad extensions (sitelinks, callouts)
- Suboptimal bidding strategy for campaign goal
- Quality Scores between 4-5 on high-spend keywords

**Low:**
- Inconsistent naming conventions
- Testing cadence longer than 90 days
- Minor structural improvements

## Output Format

The audit produces a structured report:

```
## Account Audit: [Account Name]

### Overall Score: X/10

### Critical Issues (fix immediately)
1. [Issue] — [Impact] — [Fix]

### High Priority (fix this week)
1. [Issue] — [Impact] — [Fix]

### Medium Priority (optimize this month)
1. [Issue] — [Impact] — [Fix]

### Low Priority (best practices)
1. [Issue] — [Impact] — [Fix]

### Summary
- Total issues: X
- Estimated wasted spend: $X/month
- Top 3 quick wins: ...
```

## 30/60/90-Day Action Plan

After the audit, Claude offers a phased implementation plan:

| Timeframe | Focus |
|---|---|
| **30 days** | Fix all critical and high-priority issues. Implement negative keywords. Fix conversion tracking. |
| **60 days** | Address medium-priority items. A/B test new ad copy. Adjust bidding strategies. Expand keyword coverage. |
| **90 days** | Review results of changes. Adjust CPA/ROAS targets. Expand winning campaigns. Address low-priority items. |

## Example Prompts

```
"Run a full audit of my Google Ads account"
"Give me an account health score"
"What are the biggest problems in my campaigns?"
"Audit my keyword strategy"
"Check if my conversion tracking is set up correctly"
"Where am I wasting the most money?"
"Create a 30/60/90-day optimization plan"
```

## Audit vs. Analysis

| | Analysis | Audit |
|---|---|---|
| **Scope** | Specific metrics or reports | Entire account |
| **Depth** | Surface-level with anomaly flags | Deep-dive across 7 dimensions |
| **Output** | Data tables with recommendations | Scored report with action plan |
| **When to use** | Daily/weekly check-ins | Monthly/quarterly reviews |

---

← [Analysis](google-ads-analysis) | [Write Operations →](google-ads-write)
