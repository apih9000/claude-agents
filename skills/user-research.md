# User Research Skill

## Overview
Methods and templates for conducting user research, interviews, and gathering feedback.

## Research Methods

### 1. User Interviews

**When to use**: Deep understanding of user problems, motivations, workflows

**Interview Guide Template**:
```markdown
## Interview: [Topic]
**Participant**: [Name/ID]
**Date**: [Date]
**Duration**: 30-60 minutes

### Introduction (5 min)
- Thank you for your time
- Purpose: Understand how you [do X]
- No right/wrong answers
- Recording (with permission)
- Questions confidential

### Background (10 min)
1. Tell me about your role
2. Walk me through a typical day
3. What tools do you use for [task]?

### Problem Discovery (20 min)
1. Tell me about the last time you [relevant task]
2. What was challenging about that?
3. How did you solve it?
4. What would have made it easier?
5. Have you tried [alternatives]? Why/why not?

### Solution Validation (15 min - if testing concept)
1. [Show mockup/prototype]
2. What do you think this does?
3. Would this solve [problem]? Why/why not?
4. What's missing?
5. Would you use this? Why/why not?

### Wrap-up (5 min)
1. Anything else we should know?
2. Can we follow up?
3. Know anyone else we should talk to?
```

**Best Practices**:
- Ask "why" 5 times to get to root cause
- Listen more than you talk (80/20 rule)
- Avoid leading questions
- Ask about past behavior, not future intent
- Record and transcribe (with permission)

### 2. Surveys

**When to use**: Quantitative validation, broad feedback, prioritization

**Survey Template**:
```markdown
## [Product] User Survey

### Screening
1. Do you currently use [product]?
   - Yes, regularly
   - Yes, occasionally
   - Tried once
   - Never used

### Usage
2. How often do you use [product]?
   - Daily
   - Weekly
   - Monthly
   - Rarely

3. What do you primarily use it for? (check all that apply)
   - [ ] Use case 1
   - [ ] Use case 2
   - [ ] Other: ___________

### Satisfaction
4. How satisfied are you with [product]? (1-5 scale)
   - 1 = Very unsatisfied
   - 5 = Very satisfied

5. How would you feel if you could no longer use [product]?
   - Very disappointed
   - Somewhat disappointed
   - Not disappointed

6. Would you recommend [product] to a friend? (NPS: 0-10)

### Feature Requests
7. What features are you missing? (open-ended)

8. Rate these potential features (1-5: Not useful to Very useful)
   - Feature A: [ ]
   - Feature B: [ ]
   - Feature C: [ ]

### Demographics (optional)
9. Company size: ___________
10. Role: ___________
```

### 3. Usability Testing

**When to use**: Validate designs, find UX issues before launch

**Test Script**:
```markdown
## Usability Test: [Feature]

### Setup
- [ ] Prototype/staging ready
- [ ] Screen recording
- [ ] Observer notes template
- [ ] Task scenarios prepared

### Tasks
**Task 1**: [Specific goal, e.g., "Create a new project"]
- Success criteria: User completes without help
- Observe: Clicks, hesitations, errors
- Follow-up questions:
  - What did you expect to happen?
  - Was anything confusing?
  - How would you rate this (easy/hard)?

**Task 2**: [Next scenario]
[Same structure]

### Observations
- Time to complete: ___
- Errors made: ___
- Expressed frustration: Yes/No
- Completed successfully: Yes/No

### Post-Test Questions
1. Overall, how easy was this? (1-7 scale)
2. What was most confusing?
3. What worked well?
4. Would you use this? Why/why not?
```

### 4. A/B Testing

**When to use**: Validate which option performs better

**A/B Test Plan**:
```markdown
## A/B Test: [Feature/Change]

### Hypothesis
We believe that [change] will increase [metric] because [reasoning].

### Variants
- **Control (A)**: [Current experience]
- **Variant (B)**: [New experience]

### Success Metrics
- **Primary**: [e.g., Conversion rate]
  - Current: [baseline]%
  - Target: [goal]%
- **Secondary**: [e.g., Time on page, click-through rate]

### Traffic Split
- 50% Control / 50% Variant
- Minimum sample size: [calculate based on stats]
- Duration: [1-2 weeks]

### Success Criteria
- Statistical significance: 95%
- Minimum detectable effect: [5%]

### Launch Criteria
- If B increases primary metric by [X%]: Ship variant B
- If no significant difference: Keep control
- If B decreases metric: Kill variant
```

### 5. Customer Feedback Analysis

**Sources**:
- Support tickets
- In-app feedback
- App store reviews
- Social media mentions
- Sales calls
- Churn surveys

**Analysis Template**:
```markdown
## Feedback Analysis: [Month/Quarter]

### Themes Identified
| Theme | Frequency | Severity | Quotes |
|-------|-----------|----------|---------|
| Issue A | 45 mentions | High | "..." |
| Request B | 32 mentions | Medium | "..." |
| Bug C | 28 mentions | High | "..." |

### Top Pain Points
1. **[Problem]** (45 mentions)
   - User impact: [description]
   - Segments affected: [which users]
   - Potential solution: [ideas]

2. **[Problem]** (32 mentions)
   [Same structure]

### Feature Requests by Priority
1. [Feature] - 28 requests - [Rationale]
2. [Feature] - 15 requests - [Rationale]

### Recommended Actions
- [ ] Fix critical bug C (affects 15% of users)
- [ ] Explore solution for pain point A
- [ ] Consider feature request 1 for Q2

### Sentiment Trend
- This month: [Positive/Neutral/Negative]%
- vs Last month: [+/- change]
```

## Research Repository

Keep all research organized:
```
research/
├── interviews/
│   ├── 2026-01-user-interview-notes.md
│   └── interview-synthesis.md
├── surveys/
│   ├── nps-survey-results-Q1.csv
│   └── feature-request-survey.md
├── usability-tests/
│   ├── checkout-flow-test.md
│   └── navigation-test-recordings/
├── analytics/
│   └── monthly-dashboard-exports/
└── insights/
    └── quarterly-research-summary.md
```

## Recruiting Participants

**Where to find users**:
- Existing customers (email list)
- In-app recruitment banner
- User testing platforms (UserTesting.com, Respondent.io)
- Social media groups
- Industry forums/communities

**Incentives**:
- $50-100 gift card (B2C)
- $100-200 gift card (B2B)
- Early access to features
- Free subscription extension

## Analysis Best Practices

✅ **Do**:
- Look for patterns across multiple users (n ≥ 5)
- Separate observations from interpretations
- Share raw data with team
- Create highlight reels (5-min video clips)
- Update personas based on findings

❌ **Don't**:
- Trust single data points
- Ignore negative feedback
- Ask "Would you use this?" (people lie)
- Let HiPPO (Highest Paid Person's Opinion) override data
- Do research without a clear question

## Usage in Claude Code

**Example prompts**:
```
Use user-research skill to create an interview guide for
understanding how users manage projects

Use user-research skill to analyze these support tickets
and identify common themes: [paste tickets]

Use user-research skill to design an NPS survey for
my SaaS product
```
