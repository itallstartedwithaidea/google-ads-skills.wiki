# google-ads-write

**Safe Google Ads write operations using the Confirm-Execute-Postcheck (CEP) protocol.**

---

## Overview

The write skill teaches Claude how to make changes to your Google Ads account — pausing campaigns, adjusting bids, updating budgets, adding keywords, and creating ads. Every single mutation follows the **CEP protocol**, meaning Claude will never make a change without showing you exactly what will happen and getting your explicit approval first.

## When This Skill Activates

Claude loads this skill when you want to:

- Pause or enable campaigns, ad groups, or ads
- Change keyword bids or campaign budgets
- Add or remove negative keywords
- Create new campaigns, ad groups, or ads
- Apply Google's optimization recommendations
- Make any modification to your Google Ads account

## The CEP Protocol

**CEP** stands for **Confirm → Execute → Post-check**. It is a three-step safety protocol that applies to every write operation with zero exceptions.

### Step 1: Confirm

Before making any change, Claude presents exactly what will happen:

```
┌─────────────────────────────────────────────┐
│  PROPOSED CHANGE                             │
│                                              │
│  Action:  Pause campaign                     │
│  Account: 123-456-7890                       │
│  Target:  "Brand - Competitor Terms" (#123)  │
│  Before:  ENABLED                            │
│  After:   PAUSED                             │
│  Risk:    Medium                             │
│                                              │
│  Type CONFIRM to proceed.                    │
└─────────────────────────────────────────────┘
```

### Step 2: Execute

Only after you explicitly say one of these:
- "confirm"
- "yes"
- "go ahead"
- "do it"
- "approved"

Claude then executes the mutation via the Google Ads API and logs the operation.

### Step 3: Post-check

After execution, Claude:
- Verifies the change took effect by querying the updated entity
- Shows a before/after comparison
- Notes how to reverse the change if needed

## Supported Operations

### Campaign Status

```
Action: update_campaign_status
Params: campaign_id, status (ENABLED | PAUSED)
Risk Level: Medium
```

Affects all ads in the campaign. Claude shows the campaign name, current status, and ad count before confirming.

### Budget Update

```
Action: update_budget
Params: budget_id, amount_micros
Risk Level: Medium
```

Claude always shows:
- Current daily budget
- New daily budget
- Estimated monthly spend (daily × 30.4)

### Keyword Bid

```
Action: update_keyword_bid / update_ad_group_bid
Params: criterion_id or ad_group_id, cpc_bid_micros
Risk Level: Low-Medium
```

Claude shows current bid, new bid, and estimated impact on position.

### Negative Keywords

```
Action: create_negative_keyword
Params: campaign_id, keyword text, match_type
Risk Level: Low
Batch: Up to 50 per call
```

Claude lists all keywords being added with their match types and the affected campaign.

### Create RSA (Responsive Search Ad)

```
Action: create_ad
Params: ad_group_id, headlines (3-15), descriptions (2-4), final_url
Risk Level: Low
```

Key rules:
- Headlines: max 30 characters each, 3-15 per ad
- Descriptions: max 90 characters each, 2-4 per ad
- **Ads are always created in PAUSED state** for review before enabling
- Claude validates character limits before submitting

### Create Campaign

```
Action: create_campaign
Params: name, channel_type, daily_budget, bidding_strategy, network_settings
Risk Level: High
```

- Always created in **PAUSED** state
- Claude shows estimated monthly cost before confirming
- Requires separate confirmation to enable after review

### Apply Recommendation

```
Action: apply_recommendation
Params: recommendation_id
Risk Level: Varies
```

Google's optimization suggestions. Claude shows exactly what each recommendation will change before applying.

## Safety Rules

These rules are non-negotiable and cannot be overridden:

| # | Rule | Reason |
|---|---|---|
| 1 | **Never skip confirmation** | Even if you say "just do it all" |
| 2 | **Never combine destructive operations** | Pause and delete require separate confirmations |
| 3 | **Always show before/after** | You must see what will change |
| 4 | **Create ads PAUSED** | Never create an ad in ENABLED state |
| 5 | **Batch limit: 50** | Max 50 operations per batch, with itemized preview |
| 6 | **No raw GAQL mutations** | Only structured mutation operations |
| 7 | **Log everything** | Every write operation is recorded |

## Rollback Awareness

After every write operation, Claude notes:

```
✓ Campaign "Brand - Competitor Terms" paused

To undo: "Enable campaign Brand - Competitor Terms"
Previous state: ENABLED since 2025-11-15
```

This makes it easy to reverse any change.

## Batch Operations

For multiple changes (e.g., pausing 5 campaigns), Claude:

1. Lists all proposed changes in a numbered table
2. Shows the total count and risk summary
3. Waits for a single CONFIRM
4. Executes all changes
5. Reports results for each item

```
Proposed: 5 campaign pauses

| # | Campaign | Current | New |
|---|---|---|---|
| 1 | Brand - Old | ENABLED | PAUSED |
| 2 | Display - Remarketing | ENABLED | PAUSED |
| 3 | Search - Generic v1 | ENABLED | PAUSED |
| 4 | Video - Awareness | ENABLED | PAUSED |
| 5 | Shopping - Clearance | ENABLED | PAUSED |

Type CONFIRM to pause all 5 campaigns.
```

## Risk Levels

| Level | Examples |
|---|---|
| **Low** | Adding negative keywords, creating a paused ad |
| **Medium** | Changing bids, adjusting budgets, pausing campaigns |
| **High** | Creating campaigns (new spend capacity), enabling paused campaigns with budget, applying recommendations that change bidding |

## Example Prompts

```
"Pause the campaign called 'Brand - Old'"
"Increase the daily budget on 'Search - Main' to $150"
"Add these negative keywords to my search campaigns: [list]"
"Create a new responsive search ad for my 'Brand' ad group"
"Set the max CPC bid to $3.50 for the keyword 'google ads management'"
"Apply the top 3 optimization recommendations"
"Create a new search campaign called 'Brand - 2026' with a $50/day budget"
```

---

← [Audit](google-ads-audit) | [Math & Forecasting →](google-ads-math)
