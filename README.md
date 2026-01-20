# Claude Code for Product Managers

A comprehensive toolkit of agents, skills, commands, and workflows specifically designed for product managers using Claude Code.

## 📦 What's Included

```
claude-agents/
├── agents/          # 10 specialized PM agents
├── skills/          # PM frameworks and methodologies
├── commands/        # Quick slash commands
├── rules/           # PM principles to follow
├── examples/        # Real-world workflows
└── docs/            # Documentation
```

---

## 🤖 Agents (10 Specialized Subagents)

**Located in**: `agents/`

| Agent | Purpose | When to Use |
|-------|---------|-------------|
| **product-planner** | Feature planning & roadmap | Planning new features, quarterly roadmaps |
| **task-writer** | Developer tickets (Jira/Linear) | Converting plans to dev tasks |
| **mvp-builder** | Rapid MVP prototyping | Building quick prototypes, testing ideas |
| **market-fit-analyzer** | Product-market fit analysis | Evaluating PMF, analyzing retention |
| **user-story-writer** | User stories & requirements | Writing requirements, breaking down epics |
| **tech-spec-writer** | Technical specifications | Documenting technical approach |
| **competitor-analyzer** | Competitive analysis | Market research, positioning |
| **metrics-dashboard** | Product metrics & KPIs | Analyzing performance, tracking OKRs |
| **doc-writer** | User documentation | Creating guides, API docs, release notes |
| **api-designer** | API design | Designing RESTful APIs, webhooks |

---

## 🎯 Skills (PM Frameworks & Knowledge)

**Located in**: `skills/`

| Skill | What It Provides |
|-------|------------------|
| **prioritization-frameworks** | RICE, ICE, Value vs Effort, Kano Model |
| **user-research** | Interview guides, surveys, usability testing |
| **roadmap-planning** | OKRs, Now-Next-Later, timeline roadmaps |

**How to use skills**:
```
Use the prioritization-frameworks skill to help me prioritize these features using RICE: [list features]
```

---

## ⚡ Commands (Quick Actions)

**Located in**: `commands/`

| Command | What It Does | Usage |
|---------|--------------|-------|
| **/plan-feature** | Create feature plan with phases, metrics, risks | `/plan-feature [feature name]` |
| **/write-prd** | Generate complete PRD | `/write-prd [feature name]` |
| **/prioritize** | Rank features using RICE/ICE | `/prioritize [list of features]` |

**How to use commands**:
```
/plan-feature Add team collaboration with @mentions
```

---

## 📏 Rules (PM Principles)

**Located in**: `rules/`

| Rule | Principle |
|------|-----------|
| **pm-principles** | 12 core PM principles (focus on problems, prioritize ruthlessly, start with MVP) |
| **always-validate** | Never build without user validation |

These rules guide how Claude Code helps with PM work:
- ✅ Always ask about the problem before solutions
- ✅ Validate assumptions with data/users
- ✅ Focus on outcomes over outputs
- ✅ Document the "why" behind decisions

---

## 📚 Examples (Real Workflows)

**Located in**: `examples/`

| Example | Description |
|---------|-------------|
| **feature-planning-workflow** | End-to-end: Idea → Validation → Build → Launch → Iterate |

See complete 7-week workflow with all agents and commands used.

---

## 🚀 Installation

### Step 1: Clone/Download This Repository

```bash
git clone https://github.com/apih9000/claude-agents.git
cd claude-agents
```

### Step 2: Copy to Claude Code Directory

Claude Code reads from `~/.claude/` directory:

```bash
# Create Claude directory structure
mkdir -p ~/.claude/agents ~/.claude/skills ~/.claude/commands ~/.claude/rules

# Copy agents
cp agents/*.md ~/.claude/agents/

# Copy skills
cp skills/*.md ~/.claude/skills/

# Copy commands
cp commands/*.md ~/.claude/commands/

# Copy rules
cp rules/*.md ~/.claude/rules/
```

### Step 3: Verify Installation

```bash
ls ~/.claude/agents/     # Should show 10 agent files
ls ~/.claude/skills/     # Should show 3 skill files
ls ~/.claude/commands/   # Should show 3 command files
ls ~/.claude/rules/      # Should show 2 rule files
```

### Step 4: Restart Claude Code

If Claude Code is running, restart it to load the new files.

---

## 📖 How to Use

### Using Agents

Agents are automatically invoked by Claude Code based on your request:

```
# Automatic invocation
"Help me plan a video streaming feature for my online school"
→ Claude automatically uses product-planner agent

"Create a Jira ticket for this bug fix"
→ Claude automatically uses task-writer agent
```

**Explicit invocation**:
```
Use the product-planner agent to help me plan a live streaming feature
```

### Using Skills

Skills provide frameworks and knowledge:

```
Use the prioritization-frameworks skill to prioritize these features using RICE:
1. Dark mode
2. Export to PDF
3. Mobile app
4. API access
```

### Using Commands

Commands are quick slash commands:

```
/plan-feature Team collaboration with @mentions

/write-prd Export to PDF functionality

/prioritize [list of 5 features]
```

---

## 🎯 Common Workflows

### Workflow 1: Planning a New Feature

```
1. /plan-feature [feature name]
   → Gets: Problem statement, phased approach, metrics

2. Use user-research skill to create interview guide
   → Validate with 5-10 users

3. Use competitor-analyzer agent to research competitors
   → Understand market standards

4. /prioritize against other features
   → Decide if/when to build

5. /write-prd [feature name]
   → Create detailed specification

6. Use task-writer agent to create tickets
   → Convert PRD to dev tasks
```

### Workflow 2: Analyzing Product Performance

```
1. Use metrics-dashboard agent to analyze metrics
   → Understand current performance

2. Use market-fit-analyzer to assess PMF
   → Determine if you have product-market fit

3. Use the roadmap-planning skill to create quarterly OKRs
   → Set goals based on findings

4. Use product-planner to prioritize improvements
   → Focus on high-impact changes
```

### Workflow 3: Building an MVP

```
1. Use market-fit-analyzer to validate idea
   → Ensure problem is real

2. Use mvp-builder agent for tech stack
   → Choose fastest approach

3. /plan-feature with MVP scope
   → Define minimum feature set

4. Use user-story-writer for requirements
   → Create user stories

5. Use doc-writer for getting started guide
   → Document for users
```

---

## 💡 Pro Tips

### 1. Provide Context

**❌ Vague**:
```
Help me plan a feature
```

**✅ Specific**:
```
I'm building an online school platform with Gcore video streaming.
Use product-planner to plan a live streaming feature.
Context: 100 students, budget $0-50/month, need subscriber-only access.
```

### 2. Chain Agents Together

```
First use product-planner to create a feature plan,
then use user-story-writer to create user stories,
then use task-writer to convert to Jira tickets.
```

### 3. Reference Previous Work

```
Based on the feature plan we just created,
use mvp-builder to help me build a quick prototype.
```

### 4. Use Skills for Frameworks

```
Use prioritization-frameworks skill with ICE scoring instead of RICE
```

### 5. Iterate and Refine

```
The PRD is too technical. Use doc-writer to create a
customer-facing version that explains the benefits.
```

---

## 🔧 Customization

### Edit Existing Files

```bash
# Edit an agent
code ~/.claude/agents/product-planner.md

# Edit a skill
code ~/.claude/skills/prioritization-frameworks.md

# Edit a command
code ~/.claude/commands/plan-feature.md
```

### Add Your Own

Create new files in the appropriate directories:

**New agent**:
```bash
nano ~/.claude/agents/my-custom-agent.md
```

**New skill**:
```bash
nano ~/.claude/skills/my-framework.md
```

**New command**:
```bash
nano ~/.claude/commands/my-command.md
```

---

## 📊 Agent Reference Matrix

### When to Use Which Agent

| Scenario | Primary Agent | Supporting Agents |
|----------|--------------|-------------------|
| Plan quarterly roadmap | product-planner | competitor-analyzer, market-fit-analyzer |
| Create dev tickets | task-writer | user-story-writer, tech-spec-writer |
| Build MVP | mvp-builder | doc-writer, api-designer |
| Analyze metrics | metrics-dashboard | market-fit-analyzer |
| Research competitors | competitor-analyzer | product-planner |
| Check PMF | market-fit-analyzer | metrics-dashboard |
| Write user docs | doc-writer | user-story-writer |
| Design API | api-designer | tech-spec-writer, doc-writer |

---

## ❓ Troubleshooting

### Agents Not Working

1. **Check file location**:
   ```bash
   ls ~/.claude/agents/
   ```

2. **Check file permissions**:
   ```bash
   chmod 644 ~/.claude/agents/*.md
   ```

3. **Restart Claude Code**

### Commands Not Working

Commands use the format `/command-name`. Make sure:
- Command files are in `~/.claude/commands/`
- File names match command names (e.g., `plan-feature.md` for `/plan-feature`)

### Wrong Agent Triggered

Be more specific:
```
Specifically use the task-writer agent (not product-planner) to create a Jira ticket
```

---

## 🆚 Comparison: Before vs After

### Without This Toolkit

```
User: "Help me plan a feature"
Claude: [Generic advice about planning]
```

### With This Toolkit

```
User: "Help me plan a feature"
Claude: [Uses product-planner agent]
→ Problem statement
→ Success metrics
→ MVP vs V1 vs V2 breakdown
→ RICE prioritization
→ Technical considerations
→ Risk assessment
→ User stories
→ Next steps
```

---

## 📚 Additional Resources

### Documentation
- **README.md** (this file) - Overview and installation
- **EXAMPLES.md** - 30+ usage examples
- **QUICK-REFERENCE.md** - Cheat sheet

### Learning Resources
- [Product Management Frameworks](https://www.productplan.com/glossary/)
- [RICE Prioritization](https://www.intercom.com/blog/rice-simple-prioritization-for-product-managers/)
- [Product-Market Fit](https://www.lennysnewsletter.com/p/how-to-know-if-youve-got-productmarket)

---

## 🤝 Contributing

Found a bug? Have a suggestion? Want to add a new agent or skill?

1. **Issues**: Open an issue on GitHub
2. **Pull Requests**: Submit PR with your improvements
3. **Discussions**: Share workflows and tips

---

## 📝 License

MIT License - See LICENSE file

---

## ⭐ What's Next?

### Planned Additions
- [ ] More PM skills (pricing strategy, go-to-market)
- [ ] Industry-specific agents (B2B SaaS, consumer apps, marketplace)
- [ ] Integration examples (Jira, Linear, Notion)
- [ ] Video tutorials

### Community Contributions Welcome!

---

**Version**: 2.0.0
**Last Updated**: January 2026
**Compatible with**: Claude Code CLI
**Repository**: https://github.com/apih9000/claude-agents

---

## 🚀 Quick Start for Your Use Case

### For Online School (Your Project)

```
# 1. Plan streaming feature
/plan-feature Video streaming with Gcore for online school

# 2. Prioritize features
/prioritize
1. Video hosting (Gcore integration)
2. User authentication
3. Subscriber-only access
4. Live streaming
5. Video player

# 3. Create PRD
/write-prd Video platform with subscriber access

# 4. Build MVP
Use mvp-builder agent to choose tech stack for:
- Gcore video integration
- User auth (Supabase?)
- Payment (Stripe?)
- Frontend (Next.js?)

# 5. Create tickets
Use task-writer agent to create developer tickets for MVP phase
```

Happy product managing! 🎯
