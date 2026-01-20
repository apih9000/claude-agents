# Prioritization Frameworks Skill

## Overview
This skill provides frameworks and methods for prioritizing features, tasks, and roadmap items.

## Frameworks

### 1. RICE Score
**Formula**: (Reach × Impact × Confidence) / Effort

**Reach**: How many people will this affect in a given period?
- Number of users per quarter/month

**Impact**: How much will this impact each person?
- 3 = Massive impact
- 2 = High impact
- 1 = Medium impact
- 0.5 = Low impact
- 0.25 = Minimal impact

**Confidence**: How confident are you in your estimates?
- 100% = High confidence
- 80% = Medium confidence
- 50% = Low confidence

**Effort**: How much time/resources required?
- Person-months

**Example**:
```
Feature: Export to PDF
Reach: 500 users/quarter
Impact: 1 (medium)
Confidence: 80%
Effort: 2 person-months

RICE Score = (500 × 1 × 0.8) / 2 = 200
```

### 2. ICE Score
**Formula**: (Impact + Confidence + Ease) / 3

Rate each on a scale of 1-10:
- **Impact**: How much will this move the needle?
- **Confidence**: How sure are we this will work?
- **Ease**: How easy is it to implement?

**Example**:
```
Feature: Dark mode
Impact: 7 (nice to have, users request it)
Confidence: 9 (we know how to build it)
Ease: 8 (relatively simple)

ICE Score = (7 + 9 + 8) / 3 = 8.0
```

### 3. Value vs Effort Matrix

Plot features on a 2×2 grid:

```
High Value, Low Effort → Quick Wins (DO FIRST)
High Value, High Effort → Strategic Projects (PLAN CAREFULLY)
Low Value, Low Effort → Fill-ins (DO IF TIME)
Low Value, High Effort → Time Sinks (AVOID)
```

### 4. Kano Model

Categorize features:
- **Basic Needs**: Must-haves (e.g., login, core functionality)
- **Performance Needs**: More is better (e.g., speed, reliability)
- **Excitement Needs**: Delighters (e.g., unexpected features)

### 5. MoSCoW Method

Prioritize as:
- **Must Have**: Critical for launch
- **Should Have**: Important but not critical
- **Could Have**: Nice to have
- **Won't Have**: Not this time

### 6. Weighted Scoring

Create custom criteria and weights:

| Feature | Business Value (30%) | User Impact (30%) | Effort (20%) | Strategic Fit (20%) | Total |
|---------|---------------------|-------------------|--------------|---------------------|-------|
| Feature A | 9 | 8 | 3 | 7 | 7.1 |
| Feature B | 6 | 7 | 8 | 5 | 6.4 |

## Decision Framework

**When to use each:**

- **RICE**: When you have quantitative data (user numbers, conversion rates)
- **ICE**: For quick prioritization with limited data
- **Value vs Effort**: For visual communication with stakeholders
- **Kano**: When categorizing feature types
- **MoSCoW**: For release planning and MVP scoping
- **Weighted**: When multiple business objectives need balancing

## Template for Prioritization Meeting

```markdown
## Features to Prioritize

### Feature 1: [Name]
- **Description**: [Brief description]
- **RICE Score**: [Calculate]
  - Reach: [number]
  - Impact: [score]
  - Confidence: [%]
  - Effort: [person-months]
- **Category**: [Must/Should/Could/Won't]
- **Dependencies**: [Any blockers]
- **Risks**: [Potential issues]

### Feature 2: [Name]
[Same structure]

## Prioritized List

1. [Feature] - RICE: [score] - [Must Have]
2. [Feature] - RICE: [score] - [Should Have]
3. [Feature] - RICE: [score] - [Could Have]

## Next Steps
- [ ] Review with engineering
- [ ] Validate with users
- [ ] Add to roadmap
```

## Common Pitfalls

❌ **Don't**:
- Prioritize based on who shouts loudest
- Ignore effort/complexity
- Skip the "why" behind priorities
- Prioritize everything as "high"
- Forget to re-prioritize regularly

✅ **Do**:
- Use data when available
- Consider multiple stakeholder perspectives
- Document prioritization rationale
- Review priorities quarterly
- Say "no" to low-value work

## Usage in Claude Code

Invoke this skill when:
- Prioritizing backlog
- Planning quarterly roadmap
- Deciding between competing features
- Creating product strategy
- Communicating priorities to stakeholders

**Example prompt**:
```
Use the prioritization-frameworks skill to help me prioritize
these 5 features using RICE scoring: [list features with context]
```
