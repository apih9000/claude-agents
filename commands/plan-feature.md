# /plan-feature Command

## Purpose
Quickly plan a feature from idea to implementation-ready specification.

## Usage
```
/plan-feature [feature name or description]
```

## What It Does

1. **Clarifies the problem**
   - What user problem are we solving?
   - Who has this problem?
   - How are they solving it today?

2. **Defines success metrics**
   - How will we measure success?
   - What's the target improvement?

3. **Breaks down into phases**
   - MVP (Must Have)
   - V1 (Should Have)
   - V2 (Nice to Have)

4. **Identifies risks**
   - Technical risks
   - Business risks
   - Mitigation strategies

5. **Estimates effort**
   - T-shirt sizing (S/M/L/XL)
   - Dependencies
   - Timeline estimates

6. **Creates user stories**
   - Acceptance criteria
   - Edge cases
   - Success metrics

## Output Format

```markdown
## Feature Plan: [Feature Name]

### Problem Statement
[Clear description of the problem]

**Who has this problem?**
- [User segment 1]
- [User segment 2]

**Current workaround**:
[How users solve this today]

### Success Metrics
- Primary: [Key metric] - Target: [X]
- Secondary: [Supporting metrics]

### Solution Approach

#### Phase 1: MVP (Must Have)
- [ ] Core capability 1
- [ ] Core capability 2
**Why**: [Rationale for MVP scope]

#### Phase 2: Enhancement (Should Have)
- [ ] Enhancement 1
- [ ] Enhancement 2

#### Phase 3: Future (Could Have)
- [ ] Advanced feature 1

### Technical Considerations
- Architecture: [Impacts]
- Integrations: [Third-party needs]
- Performance: [Concerns]
- Security: [Requirements]

### Dependencies
- **Blocked by**: [What must happen first]
- **Blocks**: [What depends on this]

### Risks & Mitigations
| Risk | Impact | Probability | Mitigation |
|------|--------|-------------|------------|
| [Risk 1] | High | Medium | [Strategy] |

### Timeline Estimate
- MVP: [Estimate] (Confidence: [%])
- V1: [Estimate]

### Next Steps
1. [ ] Validate with 5 users
2. [ ] Get engineering estimate
3. [ ] Create detailed specs
4. [ ] Add to roadmap

---

## User Stories

### Story 1: [Title]
**As a** [user type]
**I want to** [action]
**So that** [benefit]

**Acceptance Criteria**:
- [ ] Criterion 1
- [ ] Criterion 2

**Priority**: Must Have | Effort: M
```

## Example

```
/plan-feature Add export to PDF functionality
```

**Output**:
```markdown
## Feature Plan: Export to PDF

### Problem Statement
Users need to share project reports with stakeholders who don't
have access to our platform. Currently, they take screenshots or
copy-paste into Word, which is time-consuming and looks unprofessional.

**Who has this problem?**
- Project managers sharing with executives
- Consultants delivering to clients
- Team leads creating reports

**Current workaround**:
Taking screenshots, copy-pasting into Google Docs, using browser print

### Success Metrics
- Primary: 30% of active users export at least once per month
- Secondary:
  - Reduces time to create report from 30min to 2min
  - NPS increase for PM segment

### Solution Approach

#### Phase 1: MVP
- [ ] Export single project as PDF
- [ ] Include: project name, tasks, status, dates
- [ ] Basic styling (logo, colors)
**Why**: Tests demand, simple scope

#### Phase 2: Enhancement
- [ ] Customize what to include (filter sections)
- [ ] Choose template styles
- [ ] Export multiple projects

#### Phase 3: Future
- [ ] Scheduled exports (email weekly report)
- [ ] Export to Excel
- [ ] White-label branding

### Technical Considerations
- **Architecture**: Server-side PDF generation (puppeteer/wkhtmltopdf)
- **Performance**: Async job queue for large exports
- **Security**: Signed URLs, expire after 24h
- **Storage**: S3 for temporary files

### Dependencies
- **Blocked by**: None
- **Blocks**: Scheduled reports feature

### Risks & Mitigations
| Risk | Impact | Probability | Mitigation |
|------|--------|-------------|------------|
| PDF generation slow | High | Medium | Async with email delivery |
| Large files crash | Medium | Low | Size limits + pagination |
| Styling inconsistent | Low | High | Test across browsers |

### Timeline Estimate
- MVP: 2 weeks (Confidence: 80%)
- V1: +1 week

### Next Steps
1. [ ] Show mockup to 5 PMs for feedback
2. [ ] Engineering feasibility review
3. [ ] Choose PDF library
4. [ ] Create detailed task tickets

---

## User Stories

### Story 1: Basic PDF Export
**As a** project manager
**I want to** export my project as PDF with one click
**So that** I can share professional reports with stakeholders

**Acceptance Criteria**:
- [ ] "Export PDF" button visible on project page
- [ ] PDF includes project name, description, all tasks
- [ ] PDF shows task status, assignee, due dates
- [ ] PDF downloads automatically
- [ ] Export completes in <10 seconds for projects <100 tasks

**Priority**: Must Have | Effort: M

[Additional stories...]
```

## When to Use

Invoke `/plan-feature` when:
- ✅ Starting a new feature
- ✅ Feature request needs clarification
- ✅ Need to scope MVP vs full version
- ✅ Planning quarterly roadmap
- ✅ Stakeholder asks "can we build X?"

## Agents Used

This command orchestrates:
1. `product-planner` - Overall feature breakdown
2. `user-story-writer` - Creates user stories
3. `tech-spec-writer` - Technical considerations

## Follow-up Commands

After `/plan-feature`, typically run:
- `/prioritize` - Compare against other features
- `/user-interview` - Validate with users
- `/write-prd` - Create detailed PRD
- `/task-writer` - Convert to dev tickets
