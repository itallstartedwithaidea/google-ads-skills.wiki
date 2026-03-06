# google-ads-math

**PPC calculations, budget projections, and forecasting — no API credentials needed.**

---

## Overview

The math skill turns Claude into a PPC calculator. Give it numbers and it runs the formulas, shows its work, and presents results in clean tables. This skill works entirely offline — no Google Ads API connection required.

## When This Skill Activates

Claude loads this skill when you ask about:

- Budget projections or forecasting
- ROAS, CPA, or CTR calculations
- Conversion rate math
- Impression share opportunity
- Break-even analysis
- "What would happen if..." scenarios
- Any PPC-related math

## Core Formulas

### Cost Per Acquisition (CPA)

```
CPA = Total Spend / Total Conversions
```

Example: $5,000 spend ÷ 100 conversions = **$50.00 CPA**

### Return on Ad Spend (ROAS)

```
ROAS = Revenue / Spend
```

Example: $15,000 revenue ÷ $5,000 spend = **3.0x ROAS** (or 300%)

### Click-Through Rate (CTR)

```
CTR = Clicks / Impressions
```

Example: 500 clicks ÷ 25,000 impressions = **2.0% CTR**

### Cost Per Click (CPC)

```
CPC = Spend / Clicks
```

Example: $5,000 spend ÷ 500 clicks = **$10.00 CPC**

### Conversion Rate (CVR)

```
CVR = Conversions / Clicks
```

Example: 100 conversions ÷ 500 clicks = **20.0% CVR**

## Projection Calculations

### Budget Projection

Given daily budget, CPC, and conversion rate:

```
Daily Clicks      = Daily Budget / CPC
Daily Conversions = Daily Clicks × CVR
Monthly Spend     = Daily Budget × 30.4
Monthly Conversions = Daily Conversions × 30.4
Monthly CPA       = Monthly Spend / Monthly Conversions
```

**Example:**

| Input | Value |
|---|---|
| Daily Budget | $75.00 |
| Avg CPC | $1.80 |
| Conversion Rate | 3.5% |

| Output | Value |
|---|---|
| Daily Clicks | 42 |
| Daily Conversions | 1.5 |
| **Monthly Spend** | **$2,280.00** |
| **Monthly Conversions** | **45** |
| **Monthly CPA** | **$50.67** |

### ROAS Target Analysis

Given current metrics and target ROAS:

```
Current ROAS    = Revenue / Spend
Gap             = Target ROAS - Current ROAS
Revenue Needed  = Spend × Target ROAS
```

### CPA Target Analysis

```
Current CPA              = Spend / Conversions
Additional Conversions   = (Spend / Target CPA) - Current Conversions
```

### Conversion Forecast

```
Projected Conversions = Daily Conversions × Forecast Days
Projected Spend       = Daily Spend × Forecast Days
Projected CPA         = Projected Spend / Projected Conversions
```

## Impression Share Opportunity

This is one of the most powerful calculations. Given your current impression share, it estimates what you're missing:

```
Missed Impressions       = Total Impressions × ((1 - IS) / IS)
Potential Total          = Total Impressions + Missed Impressions
Estimated Missed Clicks  = Missed Impressions × CTR
Estimated Missed Convs   = Missed Clicks × CVR
Estimated Missed Revenue = Missed Convs × Avg Conv Value
```

**Example:**

| Input | Value |
|---|---|
| Current Impression Share | 60% |
| Total Impressions | 30,000 |
| CTR | 3.5% |
| CVR | 4.0% |
| Avg Conversion Value | $120 |

| Output | Value |
|---|---|
| Missed Impressions | 20,000 |
| Missed Clicks | 700 |
| Missed Conversions | 28 |
| **Missed Revenue** | **$3,360** |

## Break-Even ROAS

How much revenue you need per $1 of ad spend to break even, based on profit margin:

```
Break-Even ROAS = 1 / Profit Margin
```

| Profit Margin | Break-Even ROAS |
|---|---|
| 80% | 1.25x |
| 50% | 2.00x |
| 30% | 3.33x |
| 20% | 5.00x |
| 10% | 10.00x |

If your ROAS is above your break-even ROAS, you're profitable on ad spend.

## Bid Estimation

```
Approximate rule: each Quality Score point ≈ 10-15% CPC reduction
QS 10 vs QS 5: roughly 50% cheaper CPC at the same position
```

| Quality Score | Relative CPC |
|---|---|
| 10 | 0.50x (50% discount) |
| 8 | 0.75x |
| 7 | 1.00x (baseline) |
| 5 | 1.50x |
| 3 | 2.50x |
| 1 | 4.00x+ |

## Sensitivity Analysis

Claude automatically offers "what if" variations:

> "If CPC increases 20%, your CPA would rise from $50.67 to $60.80."
>
> "To maintain your $50 CPA target with a 20% CPC increase, you'd need to improve your conversion rate from 3.5% to 4.2%."

## Formatting Rules

- Dollar amounts: 2 decimal places ($50.67)
- Percentages: 1 decimal place (3.5%)
- Monthly projections: use 30.4 days (365/12)
- Always show inputs, formula, and result
- Flag unrealistic inputs (CTR > 20%, CPA < $1 on non-brand)

## Example Prompts

```
"If my daily budget is $200 with a $3 CPC and 2% conversion rate, what's my monthly CPA?"
"Calculate my ROAS: I spent $8,000 and made $28,000 in revenue"
"My impression share is 45%. How many conversions am I missing?"
"What's my break-even ROAS with a 35% profit margin?"
"Project my results for the next 90 days based on: 10 conv/day, $500/day spend"
"If I increase my budget from $100/day to $200/day, what should I expect?"
"Compare: $5 CPC at 2% CVR vs $3 CPC at 3% CVR — which is better?"
```

---

← [Write Operations](google‐ads‐write) | [MCP Server →](google‐ads‐mcp)
