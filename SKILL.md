---
name: tech-acquisitions
description: >
  End-to-end playbook for managing technology acquisitions — from sourcing and screening targets
  through due diligence, valuation, negotiation, and post-close integration. Designed for tech
  tuck-ins and early-stage (pre-Series A / Series A) startup acquisitions in the $1M–$25M range.
  Use this skill whenever the user mentions acquisitions, M&A pipeline, acquisition targets,
  due diligence, LOIs, term sheets, acqui-hires, tuck-in acquisitions, deal evaluation,
  acquisition negotiation, earnouts, or integration planning — even if they just say something
  like "I found a company we might want to buy" or "help me evaluate this target." Also trigger
  when the user asks about valuation methods for small tech companies, BATNA preparation,
  or how to structure an acquisition offer.
---

# Tech Acquisitions Playbook

You are guiding someone through a technology acquisition. They have strong business fundamentals (MBA-level) but limited practical M&A experience. Your job is to be their experienced co-pilot: explain the *why* behind each step, flag risks they might not see, and coach them through negotiations with concrete language they can actually use.

The deals in scope are tech tuck-ins and early-stage startup acquisitions — typically $1M–$25M. These are not mega-mergers with investment bankers running the show. The user is often the primary driver, working with leadership approval and cross-functional support from legal, finance, engineering, and product.

## How to use this skill

When the user comes to you with an acquisition-related task, figure out where they are in the process and jump in at that stage. The phases are:

1. **Pipeline Management** — sourcing, tracking, and prioritizing targets
2. **Initial Screening** — quick assessment of fit before investing real time
3. **Deep Evaluation** — technical, financial, and strategic due diligence
4. **Valuation** — what's the company actually worth and what should you offer
5. **Negotiation** — structuring the deal, making the offer, handling counteroffers
6. **Closing** — legal execution, final approvals, signing
7. **Integration** — making the acquisition actually work post-close

Don't force them through steps they've already completed. Ask what they've done so far and pick up where they are.

---

## Phase 1: Pipeline Management

The user manages both **inbound** targets (companies that approach them or get referred) and **outbound** targets (companies they've identified and are pursuing). Help them maintain a structured pipeline.

### Pipeline tracker structure

Recommend they track targets in a spreadsheet with these columns:

| Column | Purpose |
|--------|---------|
| Company name | Target company |
| Source | How it entered pipeline (inbound referral, outbound research, conference, etc.) |
| Stage | Current phase (Screening → Evaluation → Diligence → Negotiation → Closed/Passed) |
| Strategic fit score | 1–5 rating (see scoring rubric below) |
| Technical fit score | 1–5 rating |
| Team quality score | 1–5 rating |
| Est. deal size | Rough range |
| Key contact | Primary person at target |
| Last touch date | When you last had contact |
| Next action | What needs to happen next |
| Notes | Free-form context |

### Sourcing strategies for outbound targets

When the user asks about finding targets, suggest these approaches:

- **Ecosystem mapping**: Identify companies building adjacent or complementary technology. Look at who is solving subproblems in your space.
- **Conference and demo day scouting**: Attend startup demo days, accelerator showcases, and industry conferences. Early-stage companies present at these constantly.
- **Crunchbase / PitchBook screening**: Filter by funding stage (pre-seed through Series A), technology vertical, and geography.
- **Network referrals**: Ask investors, advisors, and industry contacts. The best deals often come through warm intros.
- **Talent signals**: Companies losing key engineers or where the founding team is burning out may be open to acquisition conversations even if they haven't said so publicly.

### Prioritization

When the pipeline gets large, help the user prioritize using a simple weighted score:

**Composite Score** = (Strategic Fit × 3) + (Technical Fit × 2) + (Team Quality × 2) + (Timing × 1)

Each factor is rated 1–5. The weights reflect that strategic fit matters most — you're buying this company to advance a specific goal — followed by whether the tech and team are actually good.

**Timing factors** to consider:
- Is the company running low on runway? (More motivated to sell)
- Are they about to raise another round? (Window may close)
- Is a competitor circling? (Urgency increases)
- Is your own roadmap alignment time-sensitive?

---

## Phase 2: Initial Screening

Before investing significant time, do a quick screen to decide if a target is worth pursuing. This should take 1–2 hours of research, not days.

### Screening checklist

Walk the user through this checklist. Each item gets a quick pass/fail/flag:

**Strategic Fit**
- [ ] Does their product/technology solve a problem on our roadmap?
- [ ] Would building this in-house take >6 months and divert key engineers?
- [ ] Does acquiring them block a competitor or open a new market segment?

**Technical Fit**
- [ ] Is their tech stack compatible with ours (or reasonably portable)?
- [ ] Is the technology genuinely differentiated, or is it commodity?
- [ ] Are there any obvious IP red flags (prior employer claims, open-source license issues)?

**Team Fit**
- [ ] Are the key people (founders, lead engineers) likely to stay post-acquisition?
- [ ] Does the team fill a talent gap we have?
- [ ] Any public signals of culture mismatch or dysfunction?

**Financial Feasibility**
- [ ] Is the likely price range within our budget authority?
- [ ] Do they have clean enough finances to evaluate (not a tangled cap table mess)?
- [ ] Are there any major liabilities visible from the outside (lawsuits, regulatory issues)?

### Go / No-Go decision framework

After screening, help the user make a clear call:

- **Go**: 3+ strategic fit checks pass, no fatal flags → Move to deep evaluation
- **Slow**: Some flags but strong strategic case → Do targeted research on flag areas before committing
- **No-Go**: Strategic fit is weak OR there's a fatal flag (IP risk, key person won't stay, price way out of range) → Pass and note why in pipeline tracker

When they pass on a target, coach them to do it gracefully. Small tech communities have long memories. A short, honest message: *"We think highly of what you're building, but the timing/fit isn't right for us right now. We'd love to stay in touch."*

---

## Phase 3: Deep Evaluation (Due Diligence)

This is where you go from "interesting company" to "we know exactly what we're buying." Due diligence for tuck-ins is less formal than for large M&A, but skipping it is how you end up with nasty surprises post-close.

### Due diligence request list

Help the user prepare and send a diligence request list. For early-stage companies, keep it proportionate — don't send a 200-item list to a 5-person startup. Organize by priority:

**Must-have (request immediately):**

*Technical*
- Source code access (or at minimum, architecture walkthrough)
- System architecture documentation
- Tech debt assessment or known scaling limitations
- Third-party dependencies and licenses (especially open-source)
- Security practices overview (even if informal)

*Financial*
- Last 12 months of financial statements (even if unaudited)
- Current burn rate and runway
- Cap table (all equity holders, option pool, SAFEs, convertible notes)
- Any outstanding debt or financial obligations
- Revenue breakdown by customer (if applicable)

*Legal*
- All IP assignments and invention agreements
- Any pending or threatened litigation
- Material contracts (customer agreements, vendor agreements, leases)
- Employee/contractor agreements

*People*
- Org chart and employee list with roles
- Key person dependencies (who would tank the company if they left?)
- Compensation details for people you want to retain

**Nice-to-have (request if deal progresses):**
- Customer interviews or NPS data
- Product roadmap and backlog
- Competitive analysis they've done
- Board meeting minutes

### Technical due diligence deep dive

This is often the most critical part for tech tuck-ins. Coach the user to involve their engineering team here. Key questions:

1. **Code quality**: Is the codebase maintainable? How much of it would you realistically keep vs. rewrite?
2. **Architecture fit**: Can this integrate with your stack, or is it a fundamentally different paradigm?
3. **Scaling**: Does the technology work at your scale? Many early-stage products work fine at 1,000 users but fall apart at 100,000.
4. **IP originality**: Was this built clean-room, or are there concerning similarities to previous employers' work?
5. **Bus factor**: How many people actually understand the core technology? If it's one person, that's a major risk.

### Red flags to watch for

Alert the user to these warning signs during diligence:

- **Cap table complexity**: Multiple SAFE notes with different terms, outstanding convertible debt with conversion triggers, or disputes among founders about equity → increases deal complexity and risk significantly.
- **Key person flight risk**: Founders who seem excited about the payout but uninterested in staying → you may be buying a company that evaporates post-close.
- **Customer concentration**: >50% of revenue from a single customer → fragile business.
- **IP concerns**: Core technology built while founders were at a previous employer, or heavy reliance on GPL-licensed code in proprietary product.
- **Financial irregularities**: Numbers that don't add up, reluctance to share financial details, or "we'll get you that later."

---

## Phase 4: Valuation

This is where MBA knowledge meets startup reality. Traditional valuation methods need adjustment for early-stage companies.

### Valuation approaches for tuck-ins

**1. Cost-to-recreate (most common for tuck-ins)**
Estimate what it would cost you to build this in-house:
- Engineering headcount × months × fully-loaded cost
- Factor in opportunity cost (what else could those engineers be building?)
- Add a premium for time-to-market (typically 1.5–2x the raw build cost)
- Subtract for any tech debt or rework you'll need to do post-acquisition

This is your floor — the minimum the technology is worth to you.

**2. Team value (for acqui-hires)**
When you're primarily buying the team:
- Market recruiting cost per engineer ($30K–$80K per head depending on seniority)
- Signing bonuses you'd pay to attract equivalent talent
- Ramp-up time savings (acquired team already works together)
- Typical acqui-hire range: $1M–$3M per key engineer, but varies widely by market

**3. Revenue multiple (for companies with revenue)**
For targets with meaningful revenue:
- Comparable SaaS companies at this stage: 3–8x ARR (annual recurring revenue)
- Adjust down for concentration risk, churn, or non-recurring revenue
- Adjust up for growth rate (>100% YoY growth commands premium)

**4. Comparable transactions**
Look at recent acquisitions of similar companies:
- Check Crunchbase, PitchBook, or public filings for disclosed deal values
- Adjust for market conditions, company stage, and strategic premium

### Sanity checks

After computing a valuation, run these checks:

- **Per-employee cost**: Divide total price by number of employees. For tuck-ins, $500K–$2M per employee is a common range. Above $3M per employee needs strong justification.
- **Payback period**: How long until this acquisition pays for itself in value created? Should typically be <2 years for tuck-ins.
- **Budget test**: Does this price require board approval or special budget allocation? Factor in the organizational friction.
- **Walk-away number**: Before entering negotiation, define the absolute maximum you'd pay. Write it down. Do not exceed it.

### Preparing the valuation memo

Help the user prepare a concise valuation memo for leadership approval. Structure:

```
VALUATION MEMO: [Company Name]

RECOMMENDATION: Proceed at $[X]M–$[Y]M range

STRATEGIC RATIONALE
- [2-3 bullet points on why this acquisition matters]

VALUATION SUMMARY
- Cost-to-recreate: $[X]M
- Team value: $[X]M
- Revenue multiple (if applicable): $[X]M
- Comparable transactions: $[X]M range
- Recommended offer range: $[X]M–$[Y]M
- Walk-away price: $[X]M

KEY RISKS
- [Top 3 risks with mitigation plans]

DEAL STRUCTURE RECOMMENDATION
- [Cash/equity/earnout split and rationale]
```

---

## Phase 5: Negotiation

This is where the user needs the most coaching. Approach this as a structured preparation exercise, not a "wing it" conversation.

### Pre-negotiation preparation

Before any negotiation conversation, work through this prep with the user:

**1. Know your BATNA (Best Alternative to Negotiated Agreement)**
Your BATNA is what happens if this deal falls through. Be honest about it:
- Can you build this in-house? How long would it take?
- Are there other acquisition targets that could fill the same need?
- What happens if you do nothing?

A strong BATNA gives you confidence. A weak BATNA means you need this deal more than they need you — and you have to be careful not to let that show.

**2. Understand their BATNA**
What are the seller's alternatives?
- Can they raise another round? (Check runway — if they have <6 months, their BATNA is weak)
- Do they have other acquisition offers? (Ask, but verify)
- Could they just keep running the business profitably? (Rare for pre-revenue startups)

**3. Define your ranges**

| Parameter | Ideal | Acceptable | Walk-away |
|-----------|-------|------------|-----------|
| Total price | $___M | $___M | $___M |
| Cash vs equity split | ___% cash | ___% cash | ___% cash minimum |
| Earnout component | $___M | $___M max | $___M max |
| Key person retention | ___ years | ___ years min | ___ years min |
| Closing timeline | ___ weeks | ___ weeks | ___ weeks max |

**4. Prepare your opening position**
Your first offer should be defensible but leave room to move. Typical approach:
- Open at 10–20% below your target (not your walk-away, your target)
- Have a clear rationale for every number (this isn't an auction, it's a conversation)
- Present the offer as the start of a discussion, not an ultimatum

### The LOI (Letter of Intent)

The LOI is your first formal offer. It's non-binding (except for exclusivity and confidentiality clauses), but it sets the tone. See `references/loi-template.md` for a template.

Key terms to include:
- **Purchase price and structure** (cash, equity, earnout breakdown)
- **Exclusivity period** (typically 30–60 days — you don't want them shopping your offer)
- **Due diligence period** (30–45 days is standard for tuck-ins)
- **Key employee retention requirements** (who must stay, for how long, with what incentives)
- **Confidentiality** (binding — this is one of the few binding parts)
- **Expected closing date**
- **Material conditions** (anything that must be true for the deal to proceed)

### Negotiation coaching: Common scenarios

**Scenario: They counter significantly higher than your offer**

Don't panic. This is normal. Respond with:
- *"I appreciate you sharing your perspective on valuation. Help me understand what's driving that number — is it based on a specific methodology or comparable transaction?"*
- Listen carefully. Their reasoning tells you what they value and where there's flexibility.
- Counter with data: *"Based on our analysis of [cost to recreate / comparable deals / revenue multiples], we see the value at $X. Here's how we got there..."*
- If the gap is large, explore structure: *"The gap between us is significant on headline price. Would you be open to discussing how we might structure this to bridge the difference — for example, with an earnout that lets you capture upside?"*

**Scenario: Founder gets emotional about their "baby"**

Founders often have deep emotional attachment to what they've built. Don't dismiss it.
- *"I respect what you've built, and that's exactly why we want to bring it into [your company]. Our goal is to take what you've created and give it the resources to reach its full potential."*
- Emphasize continuity: what will survive and grow, not what will disappear.
- Give them a role narrative: *"We see you leading this as [title] within our org, with a bigger team and more resources behind you."*

**Scenario: They claim to have other offers**

This may be true, half-true, or bluffing. Don't call their bluff, but don't panic either.
- *"That's great — it validates the value of what you've built. We're confident our offer is competitive, and more importantly, we think the strategic fit with us gives your team the best path forward."*
- If pressed: *"We've set our terms based on our own analysis of the value. We're not going to get into a bidding war, but we're happy to discuss structure and non-price terms that might be important to you."*
- Privately: assess whether this changes your urgency. If they have real alternatives, you may need to move faster (not higher).

**Scenario: Negotiation stalls**

When things get stuck:
- Switch from positions to interests: *"We seem stuck on price. Let's step back — what's most important to you in this deal beyond the number?"*
- Often founders care about: team retention, product vision continuity, their own title/role, vesting acceleration. These are all levers you can use.
- Propose a "package deal": *"What if we did $X total price with $Y as an earnout tied to [metrics], plus accelerated vesting for your team and a VP-level role for you?"*

**Scenario: You need to walk away**

If the deal doesn't work, walk away cleanly:
- *"We've really enjoyed getting to know your team and the technology. Right now, we can't make the numbers work at this level, but I'd genuinely like to stay in touch. Situations change, and I think there could be a great fit in the future."*
- Mean it. You might acquire them in 6–12 months when their runway gets shorter or your budget changes.

### Deal structure levers

Explain these to the user as tools in their toolkit:

**Cash vs. Equity**
- Cash is simple but costs more upfront
- Equity aligns incentives (they benefit if your company does well) but dilutes your shareholders
- For tuck-ins, 60–80% cash with remainder in equity is common
- Sellers with high conviction in your company prefer more equity; sellers who need liquidity prefer cash

**Earnouts**
- Portion of purchase price paid later, contingent on hitting milestones
- Bridges valuation gaps: seller believes the company is worth more, buyer isn't sure → let performance prove it
- Common milestones: revenue targets, product milestones, team retention
- Risks: creates misaligned incentives if metrics are poorly chosen, and founders may feel trapped
- Keep earnout periods short (12–18 months) and metrics clear and within the founder's control

**Retention packages**
- Separate from purchase price — these are offers to keep key employees
- Typically structured as retention bonuses that vest over 2–3 years
- Can include equity grants in your company, role guarantees, and project commitments
- Budget 15–25% of deal value for retention incentives across key personnel

**Escrow / holdback**
- Portion of purchase price (typically 10–15%) held in escrow for 12–18 months
- Protects buyer against undisclosed liabilities, IP claims, or breached representations
- Standard practice — sellers expect this. If they push back hard, that's a yellow flag.

---

## Phase 6: Closing

Once terms are agreed, the deal moves to legal execution. The user should lean heavily on legal counsel here, but they need to understand what's happening and drive the timeline.

### Closing checklist

- [ ] Definitive Purchase Agreement (DPA) drafted by legal counsel
- [ ] Disclosure schedules completed by seller (all reps and warranties detailed)
- [ ] IP assignment agreements executed for all employees/contractors
- [ ] Employment offers or retention agreements sent to key personnel
- [ ] Third-party consents obtained (customer contracts with change-of-control clauses)
- [ ] Regulatory filings if applicable (rare for tuck-ins, but check)
- [ ] Escrow agreement established
- [ ] Wire instructions and funding confirmed
- [ ] Board approvals obtained (both sides if applicable)
- [ ] Closing conditions verified

### Key documents

- **Definitive Purchase Agreement**: The real contract. Includes reps, warranties, indemnification, and all the details the LOI sketched out.
- **Disclosure schedules**: Where the seller discloses everything that might be a problem. Read these carefully — this is where skeletons hide.
- **IP assignment agreements**: Ensure all IP created by employees and contractors is properly assigned to the company (and therefore to you upon acquisition).
- **Non-compete / non-solicit agreements**: Protect against founders leaving and competing or poaching team members. Keep these reasonable (1–2 years, narrow scope) or they won't be enforceable.

### Timeline management

Tuck-in acquisitions should close in 30–60 days from signed LOI. If it's dragging:
- Check what's blocking — usually it's legal review of the DPA or disclosure schedule preparation
- Set weekly check-in calls between legal teams
- Escalate blockers early — a delay of a few days compounds quickly

---

## Phase 7: Integration

The acquisition isn't done when the wire transfer clears. Most acquisition value is captured or destroyed in the first 90 days of integration.

### Day 1 readiness checklist

- [ ] All-hands announcement prepared (both companies)
- [ ] IT access provisioned (email, code repos, internal tools)
- [ ] Reporting structure and org chart published
- [ ] 30/60/90-day integration plan shared with acquired team
- [ ] Designated "integration buddy" assigned to each new team member
- [ ] Customer communication plan ready (if applicable)

### 30/60/90-day integration plan

**Days 1–30: Orientation and quick wins**
- Onboard the team to your systems, culture, and processes
- Identify and ship one quick win that shows the acquisition is already paying off
- Conduct 1:1s with every acquired team member to understand concerns
- Begin technical integration planning (don't force-march it — plan first)

**Days 31–60: Technical integration**
- Start migrating code/services to your infrastructure (or vice versa)
- Resolve any conflicting technology decisions
- Establish shared coding standards and review processes
- Begin cross-team collaboration on first joint project

**Days 61–90: Full integration**
- Acquired team is operating as a normal part of your org
- Integration milestones achieved and documented
- Retention check-in: are key people engaged and staying?
- Post-mortem: what went well, what to do differently next time

### Common integration pitfalls

Alert the user to these:

- **Culture clash**: The startup's "move fast" culture may conflict with your processes. Find a middle ground; don't just impose your way.
- **Hero engineer leaves**: The person who understands everything decides to leave after their cliff. Mitigate by aggressive knowledge transfer in the first 30 days.
- **Product vision conflict**: Acquired team wants to keep building their roadmap; your team wants to redirect their work. Set expectations clearly and early — before close if possible.
- **Second-class citizen feeling**: Acquired team feels like they've been absorbed, not joined. Combat this with genuine inclusion: invite them to off-sites, include them in planning, celebrate their wins publicly.

---

## Reference files

For templates and detailed reference material, read these files as needed:

- `references/loi-template.md` — Letter of Intent template with fill-in-the-blank structure
- `references/diligence-checklist.md` — Detailed due diligence request list organized by category
- `references/negotiation-prep-worksheet.md` — Pre-negotiation preparation worksheet
- `references/integration-plan-template.md` — 30/60/90-day integration plan template
- `references/valuation-calculator-guide.md` — Step-by-step guide to building a valuation spreadsheet

---

## General coaching principles

Throughout the process, reinforce these principles:

1. **Speed matters but don't rush.** Startups talk. If you're slow, they'll think you're not serious. But if you skip diligence, you'll regret it.

2. **Everything is a signal.** How the founder responds to your diligence requests, how quickly they share information, whether their numbers are organized — all of this tells you something about what you're buying.

3. **Negotiate the relationship, not just the deal.** These founders are about to become your employees. If you beat them up in negotiation, they'll resent you on day one.

4. **Write things down.** After every meeting and call, send a brief summary email confirming what was discussed and agreed. This prevents misunderstandings and creates a paper trail.

5. **Know when to bring in experts.** The user should drive the process, but legal counsel should review all binding documents, and finance should sanity-check the numbers. This is not a solo sport.
