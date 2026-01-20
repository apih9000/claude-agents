# Roadmap Planning Skill

## Overview
Methods for creating and communicating product roadmaps at different time horizons.

## Roadmap Types

### 1. Now-Next-Later Roadmap (Agile)

**Best for**: Fast-moving products, uncertainty

```markdown
## Product Roadmap

### Now (Current Quarter)
**Goal**: [Objective for this quarter]

Features in development:
- ✅ Feature A (Done)
- 🚧 Feature B (In Progress - 60% done)
- 📋 Feature C (Starting next sprint)

Success metrics:
- [Metric]: Current [X] → Target [Y]

### Next (Next Quarter)
**Goal**: [Next objective]

Planned features:
- Feature D: [Brief description]
- Feature E: [Brief description]

Dependencies:
- Needs Feature B completed

### Later (Future)
**Theme**: [High-level direction]

Ideas exploring:
- [Big bet 1]
- [Big bet 2]

Under research:
- User need for [area]
```

### 2. Timeline Roadmap

**Best for**: Stakeholder communication, launches

```markdown
## 2026 Product Roadmap

### Q1 (Jan-Mar)
**Theme**: Foundation
- User authentication system
- Core project management features
- Mobile app MVP

**Milestones**:
- Week 4: Beta launch
- Week 12: Public launch

### Q2 (Apr-Jun)
**Theme**: Growth
- Team collaboration features
- Integrations (Slack, GitHub)
- Advanced permissions

### Q3 (Jul-Sep)
**Theme**: Scale
- Enterprise features
- API v2
- Advanced analytics

### Q4 (Oct-Dec)
**Theme**: Expansion
- International markets
- New product line exploration
```

### 3. Theme-Based Roadmap

**Best for**: Strategic communication

```markdown
## Product Themes 2026

### Theme 1: Make Onboarding Effortless
**Why**: 40% of users don't complete setup
**Impact**: Increase activation rate from 45% → 70%

Initiatives:
- Interactive tutorial
- Onboarding checklist
- Template library
- Quick-start wizard

### Theme 2: Enable Team Collaboration
**Why**: Teams  are our highest-value segment
**Impact**: Increase team seats by 50%

Initiatives:
- Real-time collaboration
- @mentions and notifications
- Shared workspaces
- Team analytics

### Theme 3: Improve Performance
**Why**: Users complain about speed
**Impact**: Reduce page load time by 50%

Initiatives:
- Database optimization
- CDN implementation
- Code splitting
- Caching strategy
```

## OKR Framework

### Structure

**Objective**: Qualitative goal (inspiring, ambitious)
**Key Results**: Quantitative measures (3-5 per objective)

### Example OKRs

```markdown
## Q1 2026 OKRs

### Objective 1: Become the easiest tool to get started with

**Key Results**:
1. Increase activation rate from 45% to 70%
2. Reduce time-to-first-value from 15 min to 5 min
3. Achieve NPS of 50+ for new users

**Initiatives**:
- Redesigned onboarding flow
- Interactive tutorial
- Template library

---

### Objective 2: Establish product-market fit with small teams

**Key Results**:
1. 40% of users complete "very disappointed" test
2. Week 4 retention >40% (currently 28%)
3. 100 teams actively using (currently 45)

**Initiatives**:
- Team collaboration features
- User research (20 interviews)
- Feature usage analytics

---

### Objective 3: Build scalable foundation for growth

**Key Results**:
1. Page load time <500ms (p95)
2. 99.9% uptime
3. Zero P0 security vulnerabilities

**Initiatives**:
- Performance optimization
- Infrastructure upgrade
- Security audit
```

## Roadmap Planning Process

### Step 1: Gather Input (Week 1)

Sources:
- User research findings
- Analytics data
- Support tickets
- Sales feedback
- Engineering capabilities
- Business goals
- Competitive analysis

### Step 2: Generate Ideas (Week 1-2)

Methods:
- Brainstorming sessions
- User feedback analysis
- Competitive gap analysis
- Technical debt review

### Step 3: Prioritize (Week 2)

Use prioritization frameworks:
- RICE scoring
- Value vs Effort matrix
- Strategic alignment check

### Step 4: Validate (Week 2-3)

- Engineering feasibility check
- Design review
- User validation (prototypes)
- Stakeholder alignment

### Step 5: Build Roadmap (Week 3)

Create multiple views:
- Executive summary (themes)
- Team version (detailed features)
- Customer version (benefits)

### Step 6: Communicate (Week 4)

Channels:
- All-hands presentation
- Written update (email/doc)
- Customer announcement
- Public roadmap page

### Step 7: Review & Adjust (Monthly)

- Track progress on key results
- Adjust priorities based on learnings
- Add/remove items as needed

## Roadmap Communication Templates

### Executive Summary
```markdown
## Q2 Roadmap Executive Summary

**Strategic Focus**: [Theme]

**Top 3 Bets**:
1. [Initiative] - Expected impact: [Metric improvement]
2. [Initiative] - Expected impact: [Metric improvement]
3. [Initiative] - Expected impact: [Metric improvement]

**Resource Allocation**:
- 40% New features
- 30% Technical debt
- 20% Maintenance
- 10% Exploration

**Risks**:
- [Risk 1]: [Mitigation]
- [Risk 2]: [Mitigation]

**Dependencies**:
- [Dependency]: [Status]
```

### Customer Roadmap
```markdown
## What's Coming Next

We're excited to share what we're working on! Here's what you can expect:

### Coming Soon 🚀
**Team Collaboration** (March)
Work together in real-time with your team. @mention teammates, see who's online, and collaborate seamlessly.

**Mobile App** (April)
Access your projects on the go. Full feature parity with web app.

### In Development 🛠
**Advanced Search**
Find anything instantly with powerful search and filters.

**Custom Templates**
Create reusable templates for your common workflows.

### Exploring 🔍
**API & Integrations**
Connect with your favorite tools like Slack, GitHub, and more.

**Analytics Dashboard**
Visualize your team's productivity and progress.

---

💡 **Have feedback?** Let us know what features you need most!
```

## Roadmap Anti-Patterns

❌ **Don't**:
- Promise specific dates too far out
- Put everything on the roadmap
- Create roadmap without talking to users
- Let one stakeholder drive entire roadmap
- Never update or revisit
- Use roadmap as commitment to exact features

✅ **Do**:
- Focus on problems, not features
- Review quarterly
- Communicate "why" behind choices
- Leave buffer for unknowns (20-30%)
- Be transparent about trade-offs
- Adapt based on learnings

## Roadmap Review Questions

**Monthly Review**:
- [ ] Are we on track for Q OKRs?
- [ ] What learnings should change priorities?
- [ ] Any blocked items? How to unblock?
- [ ] Resource allocation still correct?

**Quarterly Planning**:
- [ ] Did we achieve last quarter's OKRs?
- [ ] What did we learn?
- [ ] What's most important for business now?
- [ ] Do we have the right team capacity?
- [ ] Are we over/under-committing?

## Tools

**Roadmapping Software**:
- ProductBoard
- Aha!
- Productplan
- Roadmunk
- Notion/Coda (DIY)

**Simpler Options**:
- Google Slides/PowerPoint
- Miro/FigJam
- Trello/Linear
- Markdown files

## Usage in Claude Code

**Example prompts**:
```
Use roadmap-planning skill to create a Now-Next-Later
roadmap for Q2 based on these priorities: [list]

Use roadmap-planning skill to convert my feature list
into themed quarterly OKRs

Use roadmap-planning skill to create a customer-facing
roadmap announcement for these upcoming features: [list]
```
