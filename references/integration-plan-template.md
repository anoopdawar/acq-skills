# 30/60/90-Day Integration Plan Template

Use this template to create a concrete integration plan for each acquisition. Fill it in before closing so the acquired team sees a clear path from day one.

---

## Deal Summary

| Field | Details |
|-------|---------|
| Acquired company | |
| Close date | |
| Integration lead (your side) | |
| Integration lead (their side) | |
| Number of people joining | |
| Primary strategic objective | |
| Key success metric at 90 days | |

---

## Pre-Close Preparation (2 weeks before close)

These tasks must be completed before the deal closes so day one is smooth.

### IT & Access
- [ ] Email accounts created (or migration plan ready)
- [ ] Laptop/equipment procurement (if switching hardware)
- [ ] Access to internal tools provisioned: Slack, Jira/Linear, GitHub/GitLab, Google Workspace, etc.
- [ ] VPN / security credentials set up
- [ ] Calendar invites sent for first-week onboarding sessions

### HR & Admin
- [ ] Employment agreements or offer letters signed
- [ ] Benefits enrollment prepared (health, dental, 401k)
- [ ] Payroll setup complete
- [ ] Office space / desk assignments (if in-person)
- [ ] Onboarding buddy assigned for each new team member

### Communications
- [ ] Internal announcement drafted and approved by leadership
- [ ] External announcement / press release drafted (if applicable)
- [ ] Customer communication plan prepared (if acquired product has customers)
- [ ] FAQ document prepared for both teams addressing common questions
- [ ] Acquired team briefed on what to expect in week one

---

## Days 1–30: Orientation & Quick Wins

**Theme**: Make the acquired team feel welcome, give them context, and ship something together fast.

### Week 1: Welcome & Orientation

| Day | Activity | Owner |
|-----|----------|-------|
| Day 1 | All-hands welcome announcement + team introductions | Integration lead |
| Day 1 | 1:1 meetings: each acquired team member meets their new manager | Managers |
| Day 1 | IT setup verification — make sure everything works | IT / Onboarding buddy |
| Day 2 | Company overview: mission, strategy, org structure, how we work | Integration lead |
| Day 2 | Product overview: our products, roadmap, and where the acquired tech fits | Product lead |
| Day 3 | Engineering orientation: codebase tour, dev environment setup, CI/CD pipeline | Engineering lead |
| Day 3 | Cultural norms session: how we communicate, make decisions, handle disagreements | Integration lead |
| Day 4–5 | Shadow sessions: acquired team members sit in on team meetings, standups, reviews | Onboarding buddies |

### Weeks 2–4: Context Building & Quick Win

**Technical**
- [ ] Acquired team presents their architecture to your engineering team (knowledge transfer)
- [ ] Your team presents your architecture to acquired team
- [ ] Identify the "quick win" integration project — something small and shippable within 30 days
- [ ] Begin technical integration planning (architecture decisions, migration sequencing)
- [ ] Set up shared development environment and branch strategy

**People**
- [ ] Week 2: Integration lead does 1:1 check-ins with each acquired team member
- [ ] Week 3: Skip-level 1:1s (acquired team members meet their manager's manager)
- [ ] Invite acquired team to all relevant recurring meetings and Slack channels
- [ ] Pair programming or collaborative work sessions between teams

**Process**
- [ ] Align on sprint cadence, standup format, and project management tools
- [ ] Establish shared communication norms (Slack channels, email conventions, meeting etiquette)
- [ ] Agree on code review process for cross-team contributions

### Day 30 Milestone Check

- [ ] Quick win project shipped or demonstrably in progress
- [ ] All acquired team members have functioning access to all required systems
- [ ] Each acquired team member has had at least two 1:1s with their manager
- [ ] No unresolved IT, HR, or access issues
- [ ] Integration lead has a read on team morale and any early concerns

**Morale survey (informal)**: Ask each acquired team member three questions:
1. Do you have everything you need to do your job?
2. Is anything confusing or frustrating about how we work here?
3. On a scale of 1–10, how are you feeling about the transition?

---

## Days 31–60: Technical Integration

**Theme**: Start merging the technology. Establish shared patterns and begin migrating.

### Technical Milestones

- [ ] Integration architecture document finalized (what stays, what migrates, what gets deprecated)
- [ ] First code from acquired codebase merged into main product (or first API integration live)
- [ ] Shared coding standards documented and adopted
- [ ] Code review process running smoothly across teams
- [ ] CI/CD pipeline includes acquired team's code
- [ ] Data migration plan created and tested (if applicable)
- [ ] Security review of acquired code completed

### Operational Milestones

- [ ] Acquired team is participating fully in sprint planning and retrospectives
- [ ] Cross-team collaboration on at least one non-trivial project
- [ ] On-call or support responsibilities defined (if applicable)
- [ ] Documentation of acquired technology added to internal knowledge base

### People Milestones

- [ ] 30-day performance check-in completed for each acquired team member
- [ ] Any role or responsibility adjustments made based on first month learnings
- [ ] Acquired team members have presented their work to the broader organization (demo day, tech talk, etc.)
- [ ] Retention risk assessment: anyone showing signs of disengagement?

### Day 60 Milestone Check

- [ ] Technical integration is progressing on schedule
- [ ] No blockers or disputes about architectural direction
- [ ] Acquired team is operating at near-normal productivity
- [ ] Morale check: any issues escalated and addressed

---

## Days 61–90: Full Integration

**Theme**: The acquired team is no longer "the acquired team" — they're part of the org.

### Technical Milestones

- [ ] Core integration complete (primary product features merged or connected)
- [ ] Legacy systems / standalone infrastructure decommissioned or migration timeline set
- [ ] Monitoring and alerting set up for integrated components
- [ ] Performance testing completed at your scale

### Operational Milestones

- [ ] Acquired team is fully embedded in your sprint and planning processes
- [ ] Knowledge transfer documentation complete (no critical knowledge locked in one person's head)
- [ ] Customer-facing changes (if any) deployed and stable
- [ ] Earnout tracking metrics baselined and dashboards set up

### People Milestones

- [ ] 60-day performance reviews completed
- [ ] Career development conversations held (growth path within your company)
- [ ] Any necessary role adjustments finalized
- [ ] Team social events or offsites that include acquired members

### Day 90 Milestone Check — The Big One

This is the formal integration review. Prepare a brief report for leadership:

```
90-DAY INTEGRATION REPORT: [Acquired Company]

INTEGRATION STATUS: On Track / At Risk / Off Track

STRATEGIC OBJECTIVE
[Remind everyone why you did this deal]

KEY ACHIEVEMENTS
- [What was shipped or accomplished]
- [Team retention status: X of Y key people retained]
- [Technical integration progress: X% complete]

METRICS
- Quick win impact: [measurable result]
- Engineering velocity: [productivity measure]
- Customer impact: [if applicable]

ISSUES & RISKS
- [Any ongoing concerns]
- [Retention risks]
- [Technical challenges remaining]

NEXT STEPS (Days 91–180)
- [Continued integration milestones]
- [Upcoming earnout checkpoints]
- [Long-term roadmap for acquired technology]
```

---

## Common Integration Anti-Patterns to Avoid

**"We'll figure it out after close"**
No. Have a plan before close. The first 48 hours set the tone for the entire integration. Winging it signals to the acquired team that you don't take them seriously.

**"Just adopt our way of doing things"**
The acquired team built something good enough that you bought it. They have opinions and practices worth understanding before you override them. Listen first.

**"The founders will handle knowledge transfer"**
Don't rely on founders to transfer all knowledge. They're processing a major life event (selling their company). Distribute the knowledge transfer across the entire acquired team.

**"We'll keep the teams separate for now"**
Prolonged separation creates us-vs-them dynamics. Integrate working relationships (shared projects, pair programming, cross-team meetings) within the first two weeks. Keep reporting structures clear, but break down walls fast.

**"The earnout will keep them motivated"**
Earnouts are retention tools, not motivation tools. People stay motivated when they have meaningful work, autonomy, and feel valued. If your integration plan depends on the earnout to keep people engaged, your plan is weak.
