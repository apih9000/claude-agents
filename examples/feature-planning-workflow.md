# Feature Planning Workflow Example

## Scenario
You need to plan and ship a new feature: "Team collaboration - ability to @mention teammates"

## Full Workflow (End-to-End)

### Phase 1: Discovery & Validation (Week 1)

#### Step 1: Understand the Problem
```
Use user-research skill to analyze support tickets and identify
how often users request team collaboration features
```

**Output**: Problem synthesis
- 45 requests for @mentions in last 3 months
- Users currently: email teammates, use Slack, or add comments
- Pain: Context switching, notifications get lost

#### Step 2: User Interviews
```
Use user-research skill to create interview guide for understanding
how teams currently collaborate on tasks
```

**Actions**:
- Interview 8 team users
- Record common patterns
- Identify biggest frustrations

**Findings**:
- 7/8 users switch to Slack to notify teammates
- Want in-app notifications
- Need to know when mentioned

#### Step 3: Competitive Analysis
```
Use competitor-analyzer agent to research how Asana, Monday, Trello
handle @mentions and notifications
```

**Findings**:
- All competitors have @mentions
- Industry standard feature
- Table stakes for team products

---

### Phase 2: Planning (Week 2)

#### Step 4: Plan the Feature
```
/plan-feature Team @mentions with in-app notifications
```

**Output**: Feature plan with:
- Problem statement
- MVP scope (just @mentions, basic notifications)
- V2 scope (email notifications, notification preferences)
- Success metrics (30% of teams use @mentions weekly)
- Effort estimate (3 weeks)

#### Step 5: Prioritize
```
/prioritize
1. @mentions feature
2. Task templates
3. Dark mode
4. Export to Excel
5. Mobile app
```

**Output**:
- @mentions: RICE score 850 (P0 - high reach, medium effort)
- Decision: Prioritize for Q1

#### Step 6: Create PRD
```
/write-prd Team @mentions and notifications system
```

**Output**: Complete PRD including:
- User stories
- Acceptance criteria
- Technical requirements
- Mockups/wireframes
- Success metrics

---

### Phase 3: Design & Validation (Week 3)

#### Step 7: Design Review
**Actions**:
- Designer creates mockups in Figma
- Review with: Engineering, Design, PM

#### Step 8: Usability Testing
```
Use user-research skill to create usability test script
for @mentions feature
```

**Actions**:
- Test with 5 users
- Tasks: "Mention Jane in a comment", "Find your notifications"
- Record: Success rate, time to complete, issues

**Results**:
- 5/5 users completed successfully
- Average time: 12 seconds
- Minor issue: Notification bell not obvious (fixed)

---

### Phase 4: Development (Week 4-6)

#### Step 9: Break Down into Tasks
```
Use task-writer agent to create Jira tickets for:
- Backend: @mention parsing and notifications
- Frontend: @mention UI in comments
- Frontend: Notifications dropdown
- Testing: Unit and integration tests
```

**Output**: 12 developer tickets with:
- Acceptance criteria
- Technical details
- Testing requirements
- Priority/effort estimates

#### Step 10: Sprint Planning
**Actions**:
- Add tickets to sprint
- Engineering provides effort estimates
- Assign owners
- Set sprint goal: "Ship @mentions MVP"

---

### Phase 5: Build & Test (Week 4-6)

#### Step 11: Development
**Engineering work**:
- Week 4: Backend implementation
- Week 5: Frontend UI
- Week 6: Testing + bug fixes

**PM activities**:
- Daily standups
- Unblock engineers
- Review PRs
- Test in staging
- Prepare launch plan

#### Step 12: QA Testing
**Test checklist**:
- [ ] Can @mention users in comments
- [ ] Notifications appear in real-time
- [ ] Email notifications work
- [ ] Works on mobile
- [ ] No performance issues
- [ ] Accessibility (keyboard nav)

---

### Phase 6: Launch (Week 7)

#### Step 13: Soft Launch
**Actions**:
- Enable for internal team first (dogfooding)
- Collect feedback
- Fix critical issues
- Enable for 10% of users (feature flag)

#### Step 14: Documentation
```
Use doc-writer agent to create:
- User guide: "How to @mention teammates"
- Help article: "Managing your notifications"
- Release notes announcement
```

#### Step 15: Gradual Rollout
**Feature flag rollout**:
- Day 1: 10% of users
- Day 3: 25% of users (monitor metrics)
- Day 5: 50% of users
- Day 7: 100% of users

#### Step 16: Launch Communication
**Channels**:
- In-app announcement banner
- Email to all team users
- Blog post
- Social media
- Update public roadmap

---

### Phase 7: Measure & Iterate (Week 8+)

#### Step 17: Monitor Launch
```
Use metrics-dashboard agent to track:
- @mention usage rate
- Notification engagement
- Error rates
- User feedback
```

**Week 1 metrics**:
- 35% of teams used @mentions (target: 30%) ✅
- Average 8 mentions per team per day
- 92% notification click-through rate
- 3 minor bugs reported (fixed)

#### Step 18: Gather Feedback
**Methods**:
- In-app survey: "How useful are @mentions?" (1-5)
- Support ticket monitoring
- User interviews with 5 teams

**Feedback**:
- ✅ "Love this! No more Slack switching"
- ✅ "Notifications work great"
- ⚠️ "Want to mute notifications for specific projects"
- ⚠️ "Need @channel to notify whole team"

#### Step 19: Iterate
**V2 planning**:
```
/plan-feature Notification preferences and @channel
```

**Based on feedback**:
- P0: Notification muting (high demand, low effort)
- P1: @channel feature (moderate demand, moderate effort)
- Backlog: Email digest (low priority)

---

## Key Takeaways from This Workflow

### ✅ What Went Well:
1. **Validated early**: User interviews confirmed need
2. **Started small**: MVP was focused
3. **Tested before building**: Usability testing caught issues
4. **Gradual rollout**: Caught bugs before 100% rollout
5. **Measured success**: Hit target metrics
6. **Iterated**: Feedback drove V2 planning

### 🎯 Success Metrics Met:
- Target: 30% of teams use @mentions → Actual: 35% ✅
- Notification engagement >80% → Actual: 92% ✅
- User satisfaction >4/5 → Actual: 4.3/5 ✅

### 📚 Lessons Learned:
- Notification preferences should have been in MVP
- @channel was more requested than expected
- Mobile usage was higher than anticipated

---

## Commands/Agents Used in This Workflow:

1. `user-research` skill - Interview guide, usability testing
2. `competitor-analyzer` agent - Competitive research
3. `/plan-feature` - Feature breakdown
4. `/prioritize` - RICE scoring
5. `/write-prd` - PRD generation
6. `task-writer` agent - Development tickets
7. `doc-writer` agent - User documentation
8. `metrics-dashboard` agent - Success tracking

---

## Timeline Summary:

```
Week 1: Discovery & Validation
  ├─ User research
  └─ Competitive analysis

Week 2: Planning
  ├─ Feature planning
  ├─ Prioritization
  └─ PRD creation

Week 3: Design & Validation
  ├─ Mockups
  └─ Usability testing

Week 4-6: Development
  ├─ Sprint planning
  ├─ Implementation
  └─ Testing

Week 7: Launch
  ├─ Soft launch
  ├─ Gradual rollout
  └─ Communication

Week 8+: Measure & Iterate
  ├─ Monitor metrics
  ├─ Gather feedback
  └─ Plan V2
```

**Total: 7-8 weeks from idea to shipped feature**

---

## Adapt This Workflow

**For smaller features** (1-2 weeks):
- Skip steps: 2, 8, 13
- Combine: 4+5+6 into one planning session
- Faster rollout: 0% → 100% in 2 days

**For larger features** (3+ months):
- Add: Technical spec review
- More validation: Multiple prototype iterations
- Phased rollout: MVP → V1 → V2 over quarters
- Beta program: Closed beta for 4 weeks

**For experiments** (1 week):
- Minimal validation: 3 user interviews
- No PRD: Just feature plan
- Fast build: Hacky implementation OK
- Learn fast: Ship to 5% users, measure, decide
