# google-ads-analysis

**Campaign performance analysis with GAQL query patterns, anomaly detection, and actionable recommendations.**

---

## Overview

The analysis skill teaches Claude to act as a senior Google Ads analyst. When you ask about campaign performance, ad spend, ROAS, CPA, CTR, or any reporting question, Claude uses structured GAQL (Google Ads Query Language) queries and presents findings with anomaly flags and prioritized recommendations.

## When This Skill Activates

Claude loads this skill when you ask about:

- Campaign performance, ad spend, or metrics
- ROAS, CPA, CTR, conversion rates
- Keyword performance or quality scores
- Search term reports or wasted spend
- Device or geographic breakdowns
- Impression share analysis
- Period-over-period comparisons
- Any Google Ads reporting question

## GAQL Query Library

The skill includes ready-to-use GAQL templates for common reports:

### Campaign Performance

```sql
SELECT
  campaign.id, campaign.name, campaign.status,
  campaign.advertising_channel_type, campaign.bidding_strategy_type,
  campaign_budget.amount_micros,
  metrics.cost_micros, metrics.clicks, metrics.impressions,
  metrics.conversions, metrics.conversions_value,
  metrics.ctr, metrics.average_cpc, metrics.cost_per_conversion
FROM campaign
WHERE segments.date DURING LAST_30_DAYS
ORDER BY metrics.cost_micros DESC
```

### Search Terms (Wasted Spend)

```sql
SELECT
  search_term_view.search_term, search_term_view.status,
  campaign.name, ad_group.name,
  metrics.cost_micros, metrics.clicks, metrics.impressions, metrics.conversions
FROM search_term_view
WHERE segments.date DURING LAST_30_DAYS
  AND metrics.conversions = 0
ORDER BY metrics.cost_micros DESC
LIMIT 100
```

### Keyword Quality Scores

```sql
SELECT
  ad_group_criterion.keyword.text,
  ad_group_criterion.keyword.match_type,
  ad_group_criterion.quality_info.quality_score,
  ad_group_criterion.quality_info.creative_quality_score,
  ad_group_criterion.quality_info.post_click_quality_score,
  ad_group_criterion.quality_info.search_predicted_ctr,
  campaign.name, ad_group.name,
  metrics.cost_micros, metrics.clicks, metrics.impressions, metrics.conversions
FROM keyword_view
WHERE segments.date DURING LAST_30_DAYS
ORDER BY metrics.cost_micros DESC
```

### Device Performance

```sql
SELECT
  segments.device, metrics.cost_micros, metrics.clicks,
  metrics.impressions, metrics.conversions, metrics.conversions_value
FROM campaign
WHERE segments.date DURING LAST_30_DAYS
```

### Impression Share

```sql
SELECT
  campaign.name,
  metrics.search_impression_share,
  metrics.search_budget_lost_impression_share,
  metrics.search_rank_lost_impression_share
FROM campaign
WHERE segments.date DURING LAST_30_DAYS
```

### Geographic Performance

```sql
SELECT
  geographic_view.country_criterion_id,
  geographic_view.location_type,
  metrics.cost_micros, metrics.clicks, metrics.impressions,
  metrics.conversions, metrics.conversions_value
FROM geographic_view
WHERE segments.date DURING LAST_30_DAYS
ORDER BY metrics.cost_micros DESC
```

### Ad Performance

```sql
SELECT
  ad_group_ad.ad.id, ad_group_ad.ad.name,
  ad_group_ad.ad.type, ad_group_ad.ad.final_urls,
  ad_group_ad.ad.responsive_search_ad.headlines,
  ad_group_ad.ad_strength,
  campaign.name, ad_group.name,
  metrics.cost_micros, metrics.clicks, metrics.impressions,
  metrics.conversions, metrics.ctr
FROM ad_group_ad
WHERE segments.date DURING LAST_30_DAYS
ORDER BY metrics.impressions DESC
```

## Anomaly Detection

Claude automatically flags these in any analysis:

| Anomaly | Threshold | Severity |
|---|---|---|
| Zero-conversion spend | Campaign with spend > $50 and 0 conversions | **Critical** |
| CPA spike | CPA increased > 20% vs previous period | **High** |
| Budget capped | Spend ≥ 95% of daily budget | **Medium** |
| Low Quality Score | QS < 5 on keywords with > 100 impressions | **Medium** |
| CTR drop | CTR decreased > 15% vs previous period | **Medium** |
| Impression share loss (budget) | > 20% lost to budget | **High** |
| Impression share loss (rank) | > 30% lost to rank | **Medium** |

## Cost Formatting

Google Ads API returns monetary values in **micros** (1/1,000,000 of the currency unit):

| API Value | Display Value |
|---|---|
| `cost_micros = 1500000` | `$1.50` |
| `campaign_budget.amount_micros = 50000000` | `$50.00/day` |
| `cpc_bid_micros = 2500000` | `$2.50` |

Claude always converts micros to dollars with 2 decimal places.

## Output Structure

Every analysis follows this structure:

1. **Summary metrics** — Total spend, conversions, ROAS, CPA at the top
2. **Detailed breakdown** — Table by entity (campaign, keyword, search term, etc.)
3. **Anomaly flags** — Highlighted with severity level
4. **Recommendations** — Specific, actionable, prioritized

## Period-over-Period Comparisons

Ask Claude to compare two date ranges:

> "Compare my campaign performance this month vs last month"

Claude uses `BETWEEN 'YYYY-MM-DD' AND 'YYYY-MM-DD'` syntax and calculates deltas as percentage change.

## Example Prompts

```
"Show me my top 10 campaigns by spend in the last 30 days"
"Which search terms are wasting my budget?"
"What's my impression share and where am I losing it?"
"Break down my performance by device"
"Compare my Q4 results to Q3"
"Which keywords have quality scores below 5?"
"Show me geographic performance — where are my conversions coming from?"
```

## Rate Limits

Google Ads API Basic Access: 15,000 operations/day, 4 requests/second. The skill uses `LIMIT` clauses and filters by status to minimize API usage.

---

← [Home](Home) | [Audit →](google‐ads‐audit)
