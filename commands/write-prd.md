# /write-prd Command

## Purpose
Generate a complete Product Requirements Document (PRD) for a feature.

## Usage
```
/write-prd [feature name or context]
```

## Output Structure

```markdown
# PRD: [Feature Name]

**Author**: [Name]
**Date**: [Date]
**Status**: Draft | In Review | Approved
**Reviewers**: [Names]

---

## Executive Summary
[2-3 sentences: What we're building and why]

## Goals & Success Metrics

### Business Goals
- [Goal 1]
- [Goal 2]

### Success Metrics
| Metric | Baseline | Target | Timeframe |
|--------|----------|--------|-----------|
| [Primary metric] | [X] | [Y] | 3 months |
| [Secondary metric] | [A] | [B] | 3 months |

## Background & Context

### Problem Statement
[Detailed description of the user problem]

### User Research
- [Finding 1 from interviews/surveys]
- [Finding 2]
- [Data point: XX% of users mentioned this]

### Market Context
- Competitors offering similar: [List]
- Market trend: [Observation]
- Strategic importance: [Why now]

## Target Users

### Primary Persona
**Name**: [Persona name, e.g., "Sarah the Sales Manager"]
- Role: [Job title]
- Goals: [What they want to achieve]
- Pain points: [Current frustrations]
- Use case: [How they'll use this feature]

### Secondary Personas
[Brief descriptions]

## User Stories & Use Cases

### Story 1: [Title]
**As a** [user]
**I want to** [action]
**So that** [benefit]

**Scenario**:
1. User starts at [page/state]
2. User [action]
3. System [response]
4. User [next action]
5. Result: [outcome]

[Additional stories...]

## Detailed Requirements

### Functional Requirements

#### Must Have (P0)
1. **[Requirement]**
   - Description: [Details]
   - User value: [Why it matters]
   - Acceptance criteria:
     - [ ] Criterion 1
     - [ ] Criterion 2

2. **[Requirement]**
   [Same structure]

#### Should Have (P1)
[Similar format for nice-to-haves]

#### Won't Have (Out of Scope)
- [Explicitly list what's NOT included]

### Non-Functional Requirements
- **Performance**: [Load time, response time targets]
- **Security**: [Authentication, data protection needs]
- **Scalability**: [Expected load, growth plans]
- **Accessibility**: [WCAG compliance, keyboard navigation]
- **Mobile**: [Responsive requirements]

## Design & User Experience

### User Flow
```
[Start] → [Step 1] → [Step 2] → [Decision Point] → [End]
                              ↓
                          [Alt Path]
```

### Wireframes/Mockups
- [Link to Figma]
- [Embedded screenshots]

### UI States
- Empty state: [What user sees when no data]
- Loading state: [Progress indicators]
- Error state: [Error messages and recovery]
- Success state: [Confirmation feedback]

### Edge Cases
1. **What if [scenario]?**
   - Expected behavior: [Description]
2. **What if [unusual case]?**
   - Expected behavior: [Description]

## Technical Considerations

### Architecture
[High-level technical approach]

### API Changes
- New endpoints: [List]
- Modified endpoints: [List]
- Database schema changes: [Summary]

### Third-Party Dependencies
- [Service 1]: [Purpose]
- [Service 2]: [Purpose]

### Data Model
[Key entities and relationships]

## Implementation Plan

### Phase 1: MVP (Week 1-3)
- [ ] Backend: [Tasks]
- [ ] Frontend: [Tasks]
- [ ] Testing: [Approach]

### Phase 2: Enhancement (Week 4-6)
- [ ] [Additional features]

### Rollout Plan
- [ ] Internal dogfooding (Week 1)
- [ ] Beta users (Week 2) - 10% traffic
- [ ] General availability (Week 3) - 100% traffic

### Feature Flag
- Flag name: `enable_[feature]`
- Rollout strategy: 0% → 10% → 50% → 100%

## Dependencies & Risks

### Dependencies
| Dependency | Owner | Status | Blocker? |
|------------|-------|--------|----------|
| [Item 1] | [Team] | Done | No |
| [Item 2] | [Team] | In Progress | Yes |

### Risks
| Risk | Impact | Probability | Mitigation |
|------|--------|-------------|------------|
| [Risk 1] | High | Low | [Plan] |

## Launch Plan

### Pre-Launch Checklist
- [ ] Feature complete and tested
- [ ] Documentation written
- [ ] Support team trained
- [ ] Analytics tracking implemented
- [ ] Marketing assets ready

### Communication Plan
- **Internal**: [All-hands announcement, Slack post]
- **Customers**: [Email, in-app notification, blog post]
- **Public**: [Social media, press release if major]

### Success Validation
**1 week post-launch:**
- [ ] Review usage metrics
- [ ] Monitor error rates
- [ ] Collect user feedback

**1 month post-launch:**
- [ ] Evaluate against success metrics
- [ ] Decide: iterate, expand, or sunset

## Open Questions
- [ ] [Question 1] - Owner: [Name] - Due: [Date]
- [ ] [Question 2] - Owner: [Name] - Due: [Date]

## Appendix

### Research Data
- [Links to interview transcripts]
- [Survey results]
- [Analytics screenshots]

### Alternative Approaches Considered
**Approach A**: [Description]
- Pros: [List]
- Cons: [List]
- Why rejected: [Reason]

**Approach B**: [Chosen approach]
- Pros: [List]
- Cons: [List]
- Why chosen: [Reason]

### References
- [Competitive analysis doc]
- [Design specs]
- [Technical specs]

---

## Approval

- [ ] Product: [Name]
- [ ] Engineering: [Name]
- [ ] Design: [Name]
- [ ] Marketing: [Name]

**Approved on**: [Date]
```

## Example

```
/write-prd Commenting system for project tasks
```

## Agents Used
- `product-planner` - Requirements breakdown
- `user-story-writer` - User stories
- `tech-spec-writer` - Technical sections
- `doc-writer` - Documentation structure

## Follow-up Commands
- `/task-writer` - Convert PRD to dev tickets
- `/plan-feature` - If PRD too detailed, start with lighter plan
