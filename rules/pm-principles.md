# PM Principles Rule

## Core Product Management Principles

These principles should guide all PM work and decision-making.

## 1. Focus on Problems, Not Solutions

❌ **Wrong**: "We need a dashboard"
✅ **Right**: "Users can't quickly see their key metrics"

**Always ask**:
- What problem are we solving?
- Who has this problem?
- How do they solve it today?
- Why is this important now?

**Before proposing a feature**:
1. Validate the problem exists (user interviews, data)
2. Understand the root cause
3. Explore multiple solutions
4. Choose the simplest one that solves the problem

## 2. Prioritize Ruthlessly

Not everything can be P0. Most things should not be built.

**Default to "No"**:
- Saying yes to everything means nothing ships
- Every "yes" is a "no" to something else
- Focus wins, diffusion loses

**Prioritization Questions**:
- Does this align with our strategy?
- Will this move our key metrics?
- Can only we build this (differentiation)?
- What's the opportunity cost?

**The 80/20 Rule**:
- 80% of value from 20% of features
- Focus on the 20%

## 3. Start with MVP, Iterate Based on Learning

❌ **Wrong**: Build everything, launch when "perfect"
✅ **Right**: Ship minimum, learn, iterate

**MVP Principles**:
- What's the smallest thing that solves the core problem?
- What can we learn without building?
- Can we fake it before we make it?

**Iteration Cycle**:
```
Build MVP → Launch → Measure → Learn → Decide
                                         ↓
                              Kill / Iterate / Double Down
```

## 4. Make Data-Informed Decisions

Use data to inform, not dictate.

**Quantitative + Qualitative**:
- Numbers tell you WHAT is happening
- Users tell you WHY it's happening
- Both are essential

**Avoid**:
- Analysis paralysis (don't wait for perfect data)
- HiPPO (Highest Paid Person's Opinion)
- Vanity metrics (total users without context)

**Use**:
- Leading indicators (engagement, activation)
- Cohort analysis (retention trends)
- Qualitative feedback (why users churn)

## 5. Communicate Context, Not Just Decisions

❌ **Wrong**: "We're building feature X"
✅ **Right**: "Users can't do Y, costing us Z. We're building X to solve this, expecting impact A."

**Always include**:
- Problem statement
- Why now
- Success criteria
- Trade-offs made
- What we're NOT doing and why

**Audiences need different levels**:
- Executives: Strategy + business impact
- Engineering: Technical requirements + priorities
- Customers: Benefits + timeline
- Stakeholders: Context + decisions

## 6. Validate Early and Often

Don't wait to show your work.

**Before building**:
- Show sketches/mockups to users
- Validate problem (not solution)
- Test prototypes

**After building**:
- Beta test with friendly users
- Measure actual usage
- Collect feedback
- Iterate or kill

**Validation Methods**:
- User interviews (5-10 users)
- Prototypes/mockups
- A/B tests
- Beta launches
- Analytics

## 7. Say "No" Gracefully

Most requests should be declined.

**How to say no**:
- ❌ "That's a bad idea"
- ❌ "We don't have time"
- ✅ "Great idea! Here's why it's not prioritized now: [reason]. Let's revisit in [timeframe] if [condition]."

**No, but...**:
- "Not now, but let's revisit in Q3"
- "Not that way, but here's an alternative"
- "Not for everyone, but we can enable it for power users"

## 8. Own Outcomes, Not Outputs

❌ **Wrong**: "We shipped 5 features"
✅ **Right**: "We increased activation by 20%"

**Focus on**:
- Business metrics (revenue, retention)
- User outcomes (problems solved)
- Learning (validated hypotheses)

**Not**:
- Features shipped
- Lines of code
- Story points completed

## 9. Balance Short-term and Long-term

**Short-term** (This quarter):
- Quick wins
- Fix critical issues
- Maintain/improve core metrics

**Long-term** (6-12 months):
- Strategic bets
- Competitive moats
- Platform investments

**Healthy split**:
- 70% short-term (keeping the lights on + incremental value)
- 20% medium-term (strategic projects)
- 10% exploration (moonshots, R&D)

## 10. Document Decisions and Rationale

Future you (and your team) will thank you.

**Document**:
- Why you chose option A over B
- What trade-offs were considered
- What you learned from failures
- What metrics informed the decision

**Don't just document WHAT, document WHY**:
- ❌ "We're building dark mode"
- ✅ "We're building dark mode because 40% of users requested it, competitors have it, and it's low effort (1 week). We're prioritizing this over feature X because it has higher RICE score (800 vs 200)."

## 11. Empathize with All Stakeholders

PMs are the glue between many groups.

**Understand perspectives**:
- **Engineering**: Needs clear requirements, hates thrash
- **Design**: Needs time to explore, values craft
- **Sales**: Needs competitive features, demos
- **Support**: Needs bug fixes, better UX
- **Executives**: Needs revenue, growth, strategy

**Your job**:
- Translate between groups
- Balance competing needs
- Make informed trade-offs
- Communicate decisions clearly

## 12. Bias Toward Action

Perfect is the enemy of done.

**Move fast**:
- Ship small, learn fast
- Done > Perfect
- Progress > Perfection

**But not recklessly**:
- Understand risks
- Have rollback plans
- Monitor metrics
- Fix fast if broken

**When stuck**:
- Set a deadline to decide
- Use a framework (RICE, pros/cons)
- Timebox research
- Make the best decision with available info

## Application in Claude Code

When helping with PM work:

✅ **Always**:
- Ask about the problem before proposing solutions
- Validate assumptions with data/users
- Consider trade-offs and alternatives
- Document the "why" behind decisions
- Focus on outcomes over outputs
- Prioritize based on impact and effort

❌ **Never**:
- Jump straight to solutions
- Assume features are needed without validation
- Ignore opportunity cost
- Skip the "why" in recommendations
- Prioritize based on who asked loudest

## Example Application

**User asks**: "Should we build a mobile app?"

**❌ Bad response**: "Yes, here's how to build it..."

**✅ Good response**:
"Let's step back. A few questions to inform this decision:

1. **Problem**: What problem would a mobile app solve?
   - Do users need mobile access?
   - What can't they do on mobile web?

2. **Data**:
   - What % of traffic is mobile?
   - Are mobile users underserved?
   - What do competitors offer?

3. **Trade-offs**:
   - Effort: 6+ months, 2 mobile developers
   - Alternative: Improve responsive web (1 month)
   - Opportunity cost: What else could we build?

4. **Success criteria**:
   - How will we measure if mobile app succeeds?
   - What's the target adoption rate?

Let's validate the need first before committing resources."

This follows principles:
- Focus on problem first ✓
- Ask for data ✓
- Consider alternatives ✓
- Define success metrics ✓
- Validate before building ✓
