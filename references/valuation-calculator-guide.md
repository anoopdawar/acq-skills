# Valuation Calculator Guide

Step-by-step instructions for building a valuation spreadsheet for tech tuck-in acquisitions. This creates a structured way to arrive at and defend your offer price.

---

## Overview

For early-stage tech acquisitions, there's no single "correct" valuation method. Instead, you triangulate from multiple approaches and use judgment to land on a range. This guide walks you through building a spreadsheet that calculates four valuation methods and produces a recommended offer range.

---

## Tab 1: Cost-to-Recreate

This is your most important valuation anchor for tuck-ins. It answers: "What would it cost us to build this ourselves?"

### How to estimate

**Row structure:**

| Component | Headcount needed | Months to build | Monthly cost per person | Subtotal |
|-----------|-----------------|-----------------|----------------------|----------|
| Core product / feature set | | | | =headcount × months × cost |
| Infrastructure / DevOps | | | | |
| Design / UX | | | | |
| Data / ML (if applicable) | | | | |
| QA / Testing | | | | |
| **Raw build cost** | | | | **=SUM** |

**Adjustments:**

| Adjustment | Multiplier | Adjusted value |
|------------|-----------|----------------|
| Opportunity cost (what else could those engineers build?) | 1.2–1.5x | =raw × multiplier |
| Time-to-market premium (competitive urgency) | 1.3–2.0x | =raw × multiplier |
| Risk adjustment (execution risk of building in-house) | 1.1–1.3x | =raw × multiplier |
| Tech debt discount (cleanup needed post-acquisition) | 0.7–0.9x | =raw × multiplier |
| **Cost-to-recreate valuation** | | **=final adjusted value** |

### Tips for filling this in

- **Fully-loaded cost** per engineer should include salary, benefits, equity, office space, tools. A reasonable US estimate is $15K–$25K/month per engineer depending on seniority and location.
- **Opportunity cost** captures that you're not just paying engineers — you're diverting them from other projects. If your roadmap is tight, this multiplier should be high.
- **Time-to-market premium** is highest when a competitor could beat you to market, or when a key customer is waiting for this capability.
- **Be honest with yourself** about the timeline. Engineers (and their managers) chronically underestimate build timelines. Use 1.5–2x whatever your initial estimate is.

---

## Tab 2: Team Value (Acqui-hire)

For deals where the team is a major part of what you're buying.

### Per-person valuation

| Role | Market salary | Recruiting cost | Signing bonus | Ramp-up savings | Per-person value |
|------|--------------|-----------------|---------------|-----------------|-----------------|
| Founder/CTO | | | | | |
| Senior Engineer | | | | | |
| Engineer | | | | | |
| Designer | | | | | |
| Other key role | | | | | |

**Recruiting cost**: What you'd pay a recruiter or spend on hiring to attract equivalent talent. Typically $30K–$80K per head for senior technical hires.

**Signing bonus**: What you'd need to offer to attract this caliber of person. $20K–$100K+ depending on the market.

**Ramp-up savings**: An acquired team that already works together is productive from day one. A newly assembled team takes 3–6 months to gel. Value this at 3–6 months of salary per person.

### Team premium

An intact, high-functioning team is worth more than the sum of its individuals:

| Factor | Value |
|--------|-------|
| Sum of per-person values | $ |
| Team cohesion premium (10–30%) | $ |
| Domain expertise premium (if specialized knowledge) | $ |
| **Team value** | **$** |

---

## Tab 3: Revenue Multiple

For targets with revenue. Skip this tab for pre-revenue companies.

### Revenue analysis

| Metric | Value | Source |
|--------|-------|--------|
| Annual Recurring Revenue (ARR) | $ | From diligence |
| Monthly Recurring Revenue (MRR) | $ | From diligence |
| Revenue growth rate (YoY) | % | Calculated |
| Net revenue retention | % | From diligence |
| Gross margin | % | From diligence |
| Customer count | | From diligence |
| Largest customer as % of revenue | % | From diligence |

### Multiple selection

| Comparable factor | Range | Your assessment | Selected multiple |
|-------------------|-------|-----------------|-------------------|
| Baseline SaaS multiple (early stage) | 3–8x ARR | | |
| Growth adjustment (>100% YoY = +2x, 50-100% = +1x) | +0–2x | | |
| Retention adjustment (>120% NRR = +1x, <90% = -2x) | -2x to +1x | | |
| Concentration risk (<5 customers = -2x) | -2x to 0 | | |
| Strategic premium (unique fit to our needs) | +0–2x | | |
| **Final multiple** | | | **X.Xx** |

**Revenue-based valuation** = ARR × Final Multiple = $___

---

## Tab 4: Comparable Transactions

Research recent acquisitions of similar companies.

| Acquired company | Acquirer | Date | Deal size | Stage | Multiple (if known) | Relevance to our deal |
|-----------------|----------|------|-----------|-------|---------------------|----------------------|
| | | | | | | High / Medium / Low |
| | | | | | | |
| | | | | | | |
| | | | | | | |

**Where to find comparable transactions:**
- Crunchbase (free tier shows some deal data)
- PitchBook (if you have access)
- TechCrunch acquisition announcements
- SEC filings (for public acquirers)
- Press releases and blog posts from acquiring companies

**Comparable transaction range**: $___M to $___M

---

## Tab 5: Valuation Summary & Recommendation

Pull all four methods together.

### Summary table

| Method | Value | Confidence | Weight |
|--------|-------|------------|--------|
| Cost-to-recreate | $ | High / Medium / Low | % |
| Team value | $ | High / Medium / Low | % |
| Revenue multiple | $ (or N/A) | High / Medium / Low | % |
| Comparable transactions | $ | High / Medium / Low | % |
| **Weighted valuation** | **$** | | **100%** |

### Weighting guidance

- **Pre-revenue tuck-in (buying tech + team)**: Cost-to-recreate 50%, Team value 30%, Comparables 20%
- **Revenue-generating target**: Revenue multiple 40%, Cost-to-recreate 25%, Team value 15%, Comparables 20%
- **Pure acqui-hire**: Team value 60%, Cost-to-recreate 20%, Comparables 20%

### Sanity checks

| Check | Value | Healthy range | Status |
|-------|-------|---------------|--------|
| Price per employee | $ | $500K–$2M | OK / High / Low |
| Payback period (value created ÷ price) | months | <24 months | OK / Concerning |
| % of annual M&A budget | % | <40% | OK / Needs approval |
| Price vs. last funding round valuation | x | 1–3x last round | OK / High / Low |

### Recommended ranges

| | Price |
|---|-------|
| **Opening offer** (10–20% below target) | $ |
| **Target price** (weighted valuation) | $ |
| **Walk-away price** (absolute maximum) | $ |
| **Stretch justification** (only if strategic urgency is extreme) | $ |

---

## How to present this to leadership

Don't dump the whole spreadsheet on them. Summarize:

1. **Lead with strategic rationale** (why this acquisition, why now)
2. **Show the range** (opening offer → walk-away)
3. **Explain your primary valuation method** and why you weighted it highest
4. **Highlight the sanity checks** that give you confidence
5. **Name the top 2–3 risks** and how deal structure mitigates them
6. **Ask for the specific approval** you need (budget, authority to negotiate, etc.)
