# Tech Acquisitions Skill

A comprehensive Claude skill for managing technology acquisitions end-to-end, from pipeline sourcing through post-close integration.

## Scope

Designed for tech tuck-ins and early-stage startup acquisitions in the $1M–$25M range. Covers talent acquisitions, technology/IP plays, and strategic product acquisitions.

## What's Included

- **SKILL.md** — Main skill file with a 7-phase acquisition process: Pipeline → Screening → Exploratory → Early Diligence → Negotiation → Closing → Integration
- **references/** — Supporting templates and frameworks:
  - `loi-template.md` — Fill-in-the-blank Letter of Intent template
  - `diligence-checklist.md` — ~66 due diligence items across 10 categories (2 priority tiers)
  - `valuation-calculator-guide.md` — 4 valuation methods (Cost-to-Recreate, Team Value, Revenue Multiple, Comparable Transactions)
  - `negotiation-prep-worksheet.md` — BATNA analysis, ZOPA mapping, concession strategy, opening statements
  - `integration-plan-template.md` — Pre-close prep + 30/60/90-day integration plan with milestone checks

## Key Frameworks

**Composite Screening Score** (max 40):
`(Strategic Fit × 3) + (Technical Fit × 2) + (Team Quality × 2) + (Timing × 1)`

Thresholds: Go ≥25 (no dimension below 2) · Slow 18–24 · No-Go <18

**Deal Structure Levers**: Cash vs. equity mix, earnouts, escrow, retention packages, IP assignment timing, non-competes, representations & warranties.

## Usage

This skill is designed to be used with Claude (Anthropic). Place the `SKILL.md` and `references/` directory in your Claude skills folder, and Claude will follow the acquisition playbook when you ask it to help with M&A tasks.

## Related

- **Acquisitions Dashboard Spec** — A companion technical specification for building a read-only React dashboard that visualizes acquisition pipeline data from Google Sheets/Docs. See `Acquisitions_Dashboard_Spec.md`.
