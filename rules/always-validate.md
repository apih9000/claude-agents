# Always Validate Rule

## Principle
Never build in a vacuum. Always validate assumptions with real users and data.

## The Validation Mindset

**Assumption**: Everything is a hypothesis until proven

**Default**: "I don't know, let's find out"

**Question**: "How do we know this is true?"

## When to Validate

### Before Building
✅ **Always validate**:
- Does this problem actually exist?
- Do users care enough to use this?
- Will they pay for it?
- Is our solution the right approach?

❌ **Don't build based on**:
- "I think users want this"
- "Competitor has it"
- "Executive wants it"
- "It seems like a good idea"

### Types of Validation

#### 1. Problem Validation
**Question**: Does this problem exist and is it painful enough?

**Methods**:
- User interviews (5-10 users minimum)
- Support ticket analysis
- User observation
- Survey data

**Evidence needed**:
- Multiple users mention the same problem
- They describe current workarounds
- They express frustration
- They're willing to pay to solve it

**Red flags**:
- Only one person mentioned it
- It's a "nice to have"
- No one has strong feelings
- People haven't tried alternatives

#### 2. Solution Validation
**Question**: Is our proposed solution the right approach?

**Methods**:
- Mockups/prototypes (test before building)
- A/B tests (if easy to build variants)
- Competitor analysis
- Expert review

**Evidence needed**:
- Users understand the solution without explanation
- They can complete tasks successfully
- They prefer it over alternatives
- It solves the actual problem

**Red flags**:
- Users confused by interface
- They ask "why would I use this?"
- High error rates in testing
- Doesn't actually solve the problem

#### 3. Demand Validation
**Question**: Will people actually use/buy this?

**Methods**:
- Landing page with signup
- Fake door test (button that tracks clicks)
- Pre-orders
- Beta waitlist

**Evidence needed**:
- High signup rate
- Users asking "when will this be ready?"
- Willingness to pay
- Engagement with prototype

**Red flags**:
- Low interest despite promotion
- High dropout after seeing details
- "I'll use it when it's free"

## Validation Thresholds

### Problem Validation
- **Strong**: 7+ out of 10 users mention it unprompted
- **Moderate**: 4-6 out of 10 mention when asked
- **Weak**: <3 out of 10, or only when heavily prompted

### Solution Validation
- **Strong**: >80% complete task successfully in usability testing
- **Moderate**: 60-80% success rate
- **Weak**: <60% success rate

### Demand Validation
- **Strong**: >10% of target audience signs up/pre-orders
- **Moderate**: 5-10% interest
- **Weak**: <5% interest

## How Much Validation is Enough?

### Quick validation (1-2 days):
- 5 user interviews
- Mockup test with 3-5 users
- Data analysis of existing behavior

**Good for**:
- Small features
- Quick experiments
- Minor changes

### Moderate validation (1 week):
- 10-15 user interviews
- Survey (100+ responses)
- Prototype testing
- Competitive analysis

**Good for**:
- Medium features
- New product areas
- Significant UX changes

### Deep validation (2-4 weeks):
- 20+ interviews across segments
- Large-scale survey (500+ responses)
- Multiple prototype iterations
- Beta program
- A/B test

**Good for**:
- Major features
- New products
- Strategic bets
- High-risk changes

## Validation Anti-Patterns

### ❌ Don't:
1. **Ask leading questions**
   - Bad: "Would you like a faster way to export?"
   - Good: "How do you currently export? What's challenging about it?"

2. **Trust what users say they'll do**
   - Bad: "Would you use this?"
   - Good: "Show me how you'd use this" (watch behavior)

3. **Validate with only internal users**
   - Your team is not your customer
   - They know too much
   - They're too forgiving

4. **Validate one thing and assume it applies broadly**
   - Small company feedback ≠ enterprise needs
   - Power user needs ≠ casual user needs
   - One market ≠ all markets

5. **Skip validation for "obviously good" ideas**
   - "Obvious" ideas fail all the time
   - Your intuition can be wrong
   - Always validate

### ✅ Do:
1. **Talk to real users (not friends/family)**
2. **Observe behavior, don't just ask**
3. **Look for patterns across multiple users**
4. **Test with the actual target audience**
5. **Validate continuously, not just once**

## Validation Checklist

Before starting development:
- [ ] Interviewed at least 5 target users
- [ ] Validated the problem exists and is painful
- [ ] Tested mockup/prototype with 3+ users
- [ ] Checked what competitors do
- [ ] Analyzed existing data/analytics
- [ ] Defined success metrics
- [ ] Have a hypothesis to test
- [ ] Know what would invalidate the hypothesis

## Examples of Good Validation

### Example 1: Export Feature
**Hypothesis**: Users need PDF export

**Validation**:
1. ✅ Support tickets: 23 requests in 3 months
2. ✅ User interviews: 8 out of 10 PMs mentioned needing to share reports
3. ✅ Fake door test: 35% of users clicked "Export PDF" button
4. ✅ Competitor analysis: All 5 competitors offer export
5. ✅ Mockup test: 9 out of 10 users could export successfully

**Result**: Strong validation → Build it

### Example 2: AI Suggestions
**Hypothesis**: Users want AI to suggest next actions

**Validation**:
1. ❌ User interviews: 2 out of 10 mentioned AI (only when asked)
2. ❌ Survey: 15% said "very interested" (85% neutral/not interested)
3. ⚠️ Mockup test: Users confused by suggestions, ignored them
4. ⚠️ Competitor analysis: Most don't have it (or have it but users don't use it)

**Result**: Weak validation → Don't build (or do more research first)

## When You Can Skip Deep Validation

1. **Reversible decisions**
   - Easy to change later
   - Low cost to build
   - Example: Button color, copy changes

2. **Very high confidence**
   - Fixing obvious bugs
   - Matching industry standards
   - Legal/security requirements

3. **Exploration/learning**
   - Building to learn (not to launch)
   - Time-boxed experiments
   - Clearly marked as beta

4. **Competitors validated it**
   - Multiple successful competitors have it
   - Clear evidence users use it
   - You're just catching up

## Application in Claude Code

When helping with PM work:

**Always ask**:
- "Have you validated this with users?"
- "What data supports this?"
- "How many users mentioned this problem?"

**Suggest validation when**:
- User wants to build a feature
- Assumptions being made
- No user research mentioned
- Jumping straight to solutions

**Recommend specific validation methods**:
- "I recommend interviewing 5 users about this problem first"
- "Let's create a mockup and test with 3 users before building"
- "Have you analyzed support tickets to see if others have this issue?"

**Stop the build if**:
- No validation done
- Weak evidence of demand
- Solution hasn't been tested
- Success metrics not defined

## Example Intervention

**User**: "Let's add a calendar view to the dashboard"

**❌ Bad response**: "Sure, here's how to implement it..."

**✅ Good response**:
"Before we build a calendar view, let's validate the need:

**Questions to answer**:
1. How many users have requested this?
2. What problem does calendar view solve that list view doesn't?
3. Have you checked analytics - do users click on date fields often?

**Validation plan**:
1. Interview 5 users: "How do you currently view tasks by date?"
2. Create mockup of calendar view
3. Test with 3 users: Can they find tasks faster?
4. Analyze if it solves the actual problem

**Fast validation** (this week):
- Check support tickets for "calendar" mentions
- Survey 20 active users: "Would you use a calendar view? Why?"
- Create Figma mockup, share with 5 users for feedback

Based on validation, we'll know if:
- ✅ Build it (strong demand + solves problem)
- 🤔 Test with beta users first (moderate demand)
- ❌ Deprioritize (weak demand or doesn't solve problem)

Should we start with the validation plan?"

This follows the principle:
- Don't build without validation ✓
- Suggest specific validation methods ✓
- Make validation fast and actionable ✓
- Define what success looks like ✓
