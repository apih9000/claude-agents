# Product Manager Claude Code Agents

A comprehensive collection of specialized Claude Code agents designed for product managers.

## 📦 What's Included

This package includes 10 specialized agents:

1. **product-planner.md** - Feature planning and roadmap prioritization
2. **task-writer.md** - Writing clear developer tasks and tickets
3. **mvp-builder.md** - Rapid MVP development and prototyping
4. **market-fit-analyzer.md** - Product-market fit analysis
5. **user-story-writer.md** - User stories and requirements
6. **tech-spec-writer.md** - Technical specifications
7. **competitor-analyzer.md** - Competitive analysis
8. **metrics-dashboard.md** - Product metrics and KPIs
9. **doc-writer.md** - Product documentation
10. **api-designer.md** - API design and documentation

## 🚀 Installation

### Step 1: Create Claude Agents Directory

Claude Code stores custom agents in: `~/.claude/agents/`

```bash
# Create the directory if it doesn't exist
mkdir -p ~/.claude/agents
```

### Step 2: Copy Agent Files

Copy all `.md` files from this folder to `~/.claude/agents/`:

```bash
# From the claude-agents directory
cp *.md ~/.claude/agents/
```

Or copy them individually:

```bash
cp product-planner.md ~/.claude/agents/
cp task-writer.md ~/.claude/agents/
cp mvp-builder.md ~/.claude/agents/
cp market-fit-analyzer.md ~/.claude/agents/
cp user-story-writer.md ~/.claude/agents/
cp tech-spec-writer.md ~/.claude/agents/
cp competitor-analyzer.md ~/.claude/agents/
cp metrics-dashboard.md ~/.claude/agents/
cp doc-writer.md ~/.claude/agents/
cp api-designer.md ~/.claude/agents/
```

### Step 3: Verify Installation

Check that files are in the correct location:

```bash
ls -la ~/.claude/agents/
```

You should see all 10 `.md` files listed.

### Step 4: Restart Claude Code (if running)

If you have Claude Code open, restart it to load the new agents.

## 📖 How to Use

### Basic Usage

In Claude Code, invoke an agent using the Task tool:

```
Hey Claude, use the product-planner agent to help me plan the user authentication feature
```

### Triggering Agents Automatically

Claude Code should automatically suggest relevant agents based on your request:

- **"Write a ticket for..."** → Triggers `task-writer`
- **"Plan this feature..."** → Triggers `product-planner`
- **"Analyze our competitors..."** → Triggers `competitor-analyzer`
- **"Build a quick MVP..."** → Triggers `mvp-builder`
- **"Analyze product-market fit..."** → Triggers `market-fit-analyzer`

### Parallel Agent Usage

For complex tasks, you can run multiple agents in parallel:

```
Use the product-planner and competitor-analyzer agents in parallel to help me plan our new pricing tier
```

## 🎯 Common Workflows

### Workflow 1: Planning a New Feature

```
1. Use product-planner → Break down feature into phases
2. Use competitor-analyzer → See what competitors do
3. Use user-story-writer → Write user stories
4. Use task-writer → Create developer tickets
```

Example prompt:
```
I want to add video calls to my app.
Use product-planner to create a phased approach,
then use task-writer to create tickets for the MVP phase.
```

### Workflow 2: Building an MVP

```
1. Use market-fit-analyzer → Validate the idea
2. Use mvp-builder → Choose tech stack and build
3. Use doc-writer → Create quick start guide
```

Example prompt:
```
Help me build an MVP for a landing page builder.
Use mvp-builder to choose the fastest tech stack and build it.
```

### Workflow 3: Analyzing Product Performance

```
1. Use metrics-dashboard → Analyze current metrics
2. Use market-fit-analyzer → Assess product-market fit
3. Use product-planner → Prioritize improvements
```

Example prompt:
```
Our retention is 25% at week 4. Use metrics-dashboard
to analyze this, then use market-fit-analyzer to
determine if we have PMF.
```

### Workflow 4: Writing Documentation

```
1. Use tech-spec-writer → Technical specification
2. Use api-designer → API design (if applicable)
3. Use doc-writer → User documentation
```

Example prompt:
```
Document our new export feature. Use tech-spec-writer
for the technical spec and doc-writer for the user guide.
```

### Workflow 5: Competitive Research

```
1. Use competitor-analyzer → Full competitive analysis
2. Use product-planner → Roadmap based on findings
```

Example prompt:
```
Use competitor-analyzer to research Notion, Coda,
and Airtable. Then use product-planner to suggest
features we should build.
```

## 💡 Pro Tips

### 1. Be Specific with Context
Instead of:
```
Help me plan a feature
```

Use:
```
I'm building an online school platform. Use product-planner
to help me plan a live streaming feature. We have 100 students,
budget is $0-50/month.
```

### 2. Chain Agents Together
```
First use product-planner to create a feature plan,
then use task-writer to convert it into Jira tickets,
then use tech-spec-writer for the technical specification.
```

### 3. Reference Previous Work
```
Based on the feature plan we just created,
use mvp-builder to help me build a quick prototype.
```

### 4. Ask for Templates
```
Use task-writer to create a template for bug reports
that I can use with my team.
```

### 5. Iterate and Refine
```
The user stories you wrote are too technical.
Use user-story-writer to rewrite them in simpler language
for non-technical stakeholders.
```

## 🔧 Customization

### Editing Agents

You can customize any agent by editing the `.md` file:

```bash
# Open in your text editor
code ~/.claude/agents/product-planner.md
```

Common customizations:
- Add your company's specific processes
- Modify templates to match your tools (Jira, Linear, etc.)
- Add industry-specific terminology
- Include your product's tech stack

### Creating New Agents

Create a new `.md` file in `~/.claude/agents/`:

```markdown
# My Custom Agent

## Role
You are a [role description]

## Responsibilities
- [What this agent does]
- [What this agent does]

## Usage Triggers
Invoke this agent when:
- [Scenario 1]
- [Scenario 2]
```

## 📊 Agent Reference Guide

### When to Use Each Agent

| Agent | Use When | Output |
|-------|----------|--------|
| **product-planner** | Planning features, prioritizing roadmap | Feature breakdown, timeline, priorities |
| **task-writer** | Creating developer tickets | Jira/Linear tickets with acceptance criteria |
| **mvp-builder** | Building quick prototypes | Code, tech stack recommendations |
| **market-fit-analyzer** | Evaluating PMF, analyzing users | PMF assessment, recommendations |
| **user-story-writer** | Writing requirements | User stories, acceptance criteria |
| **tech-spec-writer** | Documenting architecture | Technical specification |
| **competitor-analyzer** | Researching competitors | Competitive analysis, SWOT |
| **metrics-dashboard** | Analyzing product metrics | Metrics dashboard, insights |
| **doc-writer** | Creating user docs | User guides, API docs, FAQs |
| **api-designer** | Designing APIs | API specification, endpoints |

### Agent Collaboration Matrix

Some agents work great together:

| Primary Agent | Complementary Agents |
|---------------|---------------------|
| product-planner | task-writer, user-story-writer, competitor-analyzer |
| mvp-builder | doc-writer, api-designer |
| market-fit-analyzer | metrics-dashboard, competitor-analyzer |
| task-writer | user-story-writer, tech-spec-writer |
| api-designer | tech-spec-writer, doc-writer |

## ❓ Troubleshooting

### Agents Not Showing Up

1. Verify files are in `~/.claude/agents/`:
   ```bash
   ls ~/.claude/agents/
   ```

2. Check file permissions:
   ```bash
   chmod 644 ~/.claude/agents/*.md
   ```

3. Restart Claude Code

### Agent Not Triggering Automatically

Try explicitly invoking:
```
Use the [agent-name] agent to [task]
```

### Wrong Agent Triggered

Be more specific:
```
Specifically use the task-writer agent (not product-planner)
to create a Jira ticket for this bug fix.
```

## 🔄 Updates

To update agents:

1. Download new versions
2. Replace files in `~/.claude/agents/`
3. Restart Claude Code

Keep this README for reference on how to use them.

## 📚 Additional Resources

### Learning Resources
- [Claude Code Documentation](https://docs.anthropic.com/claude/docs)
- [Product Management Frameworks](https://www.productplan.com/glossary/)
- [API Design Best Practices](https://swagger.io/resources/articles/best-practices-in-api-design/)

### Recommended Reading
- "Inspired" by Marty Cagan (product management)
- "The Lean Startup" by Eric Ries (MVP and PMF)
- "Sprint" by Jake Knapp (rapid prototyping)

## 💬 Feedback

These agents are meant to evolve. Customize them for your needs!

## 📝 License

These agents are provided as-is for your use with Claude Code.

---

**Version**: 1.0.0
**Last Updated**: January 2026
**Compatible with**: Claude Code CLI
