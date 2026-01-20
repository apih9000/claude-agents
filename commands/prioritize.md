# /prioritize Command

## Purpose
Quickly prioritize a list of features/tasks using product management frameworks.

## Usage
```
/prioritize [list of items to prioritize]

# With specific framework
/prioritize --rice [items]
/prioritize --ice [items]
/prioritize --value-effort [items]
```

## What It Does

1. Analyzes each item
2. Applies prioritization framework (RICE by default)
3. Scores and ranks items
4. Provides recommendations
5. Flags quick wins and time sinks

## Output Format

```markdown
## Prioritization Results

### Framework Used: RICE

| Feature | Reach | Impact | Confidence | Effort | RICE Score | Priority |
|---------|-------|--------|------------|--------|------------|----------|
| Feature A | 1000 | 3 | 80% | 2 | 1200 | 🔥 P0 |
| Feature B | 500 | 2 | 100% | 1 | 1000 | ⭐ P1 |
| Feature C | 200 | 1 | 50% | 4 | 25 | 💤 P2 |

### Recommendations

#### 🔥 Do First (P0)
**Feature A**: Highest RICE score
- Rationale: High reach + high impact + moderate effort
- Suggested timeline: Q1

#### ⭐ Do Next (P1)
**Feature B**: Strong value, lowest effort
- Rationale: Quick win with good impact
- Suggested timeline: Q2

#### 💤 Deprioritize (P2)
**Feature C**: Low ROI
- Rationale: Low reach, uncertain, high effort
- Recommendation: Revisit after learning from A & B

### Quick Wins (High Value, Low Effort)
- Feature B

### Strategic Bets (High Value, High Effort)
- Feature A

### Time Sinks (Low Value, High Effort)
- Feature C - Consider killing

### Analysis Notes
- [Insight 1 about patterns]
- [Insight 2 about trade-offs]
- [Recommendation for sequencing]

### Next Steps
1. [ ] Validate Feature A scope with engineering
2. [ ] Start Feature B (quick win)
3. [ ] User research for Feature C (validate need)
```

## Framework Options

### RICE (Default)
Best for: Quantitative decision-making

**Parameters**:
- Reach: Users impacted per quarter
- Impact: Score 0.25-3
- Confidence: Percentage (50%-100%)
- Effort: Person-months

### ICE
Best for: Quick decisions with limited data

**Parameters** (all 1-10 scale):
- Impact: How much will it move the needle?
- Confidence: How sure are we?
- Ease: How easy to implement?

### Value vs Effort Matrix
Best for: Visual communication

**Output**: 2x2 grid
- Quick Wins: High Value, Low Effort
- Strategic: High Value, High Effort
- Fill-ins: Low Value, Low Effort
- Time Sinks: Low Value, High Effort

## Example

```
/prioritize
1. Add dark mode
2. Export to PDF
3. Real-time collaboration
4. AI-powered suggestions
5. Mobile app
```

**Output**:
```markdown
## Prioritization Results (RICE)

| Feature | Reach | Impact | Conf | Effort | RICE | Rank |
|---------|-------|--------|------|--------|------|------|
| PDF Export | 500 | 2 | 90% | 1 | 900 | 🔥 1 |
| Mobile App | 800 | 3 | 70% | 6 | 280 | ⭐ 2 |
| Real-time Collab | 400 | 3 | 60% | 8 | 90 | 💤 3 |
| Dark Mode | 600 | 1 | 100% | 0.5 | 1200 | 🔥 1 |
| AI Suggestions | 100 | 2 | 30% | 4 | 15 | ❌ 5 |

### Recommendations

#### 🔥 Immediate Priority
1. **Dark Mode** (RICE: 1200)
   - Quick win: Half week of work, massive reach
   - Impact: Frequently requested, improves satisfaction
   - Do: Next sprint

2. **PDF Export** (RICE: 900)
   - High value for PM segment (our best customers)
   - Moderate effort, high confidence
   - Do: This quarter

#### ⭐ Strong Candidates
3. **Mobile App** (RICE: 280)
   - Large investment but strategic
   - Consideration: Do we have mobile expertise?
   - Do: Q2 (after hiring mobile dev)

#### 💤 Deprioritize
4. **Real-time Collaboration** (RICE: 90)
   - High effort, uncertain value
   - Alternative: Async commenting first (MVP)
   - Do: Validate need with prototype

5. **AI Suggestions** (RICE: 15)
   - Interesting but speculative
   - Low confidence, unclear value
   - Do: Kill for now, revisit in 6 months

### Value vs Effort Plot
```
High Value │
          │ Mobile    Real-time
          │    App       Collab
          │
          │ PDF     Dark
          │ Export  Mode  AI
Low Value │              Suggestions
          └─────────────────────
           Low Effort    High Effort
```

### Strategic Insights
- **Quick Wins Available**: Dark Mode + PDF Export can ship in 3 weeks
- **Mobile is Strategic**: Requires hiring but opens new market
- **Collaboration Features**: Need more research before committing
- **AI is Premature**: Wait for better use case

### Next Actions
1. [ ] Start Dark Mode (this sprint)
2. [ ] Design PDF export (parallel track)
3. [ ] Interview 10 users about collaboration needs
4. [ ] Create mobile app hiring plan for Q2
5. [ ] Archive AI suggestions idea (revisit H2)
```

## Usage Scenarios

Use `/prioritize` when:
- ✅ Planning quarterly roadmap
- ✅ Choosing between competing features
- ✅ Backlog grooming session
- ✅ Stakeholder asks "why not feature X?"
- ✅ Need data-driven decision

## Skills & Agents Used
- `prioritization-frameworks` skill
- `product-planner` agent
- `competitor-analyzer` (for context)

## Options

```
/prioritize --rice          # Use RICE framework
/prioritize --ice           # Use ICE framework
/prioritize --moscow        # Use MoSCoW (Must/Should/Could/Won't)
/prioritize --quick         # Just rank by value/effort
```
