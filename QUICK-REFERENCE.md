# Quick Reference Card

## Installation (One-Time Setup)
```bash
mkdir -p ~/.claude/agents
cd /Users/apih/Cloud/Проекты.GCL/Claude/claude-agents
cp *.md ~/.claude/agents/
```

## Agent Cheat Sheet

| Want to... | Use this agent | Example prompt |
|------------|----------------|----------------|
| Plan a feature | `product-planner` | "Use product-planner to plan user auth feature" |
| Write a ticket | `task-writer` | "Use task-writer to create a Jira ticket for this bug" |
| Build MVP fast | `mvp-builder` | "Use mvp-builder to help me prototype a landing page" |
| Check PMF | `market-fit-analyzer` | "Use market-fit-analyzer to assess our product-market fit" |
| Write user story | `user-story-writer` | "Use user-story-writer for comments feature" |
| Write tech spec | `tech-spec-writer` | "Use tech-spec-writer to spec out file upload" |
| Research competitors | `competitor-analyzer` | "Use competitor-analyzer to research Notion and Coda" |
| Analyze metrics | `metrics-dashboard` | "Use metrics-dashboard to diagnose retention drop" |
| Write docs | `doc-writer` | "Use doc-writer to create a getting started guide" |
| Design API | `api-designer` | "Use api-designer for blog posts CRUD API" |

## Common Workflows

### 📋 Planning New Feature
```
product-planner → user-story-writer → task-writer
```

### 🚀 Building MVP
```
market-fit-analyzer → mvp-builder → doc-writer
```

### 📊 Product Audit
```
metrics-dashboard → market-fit-analyzer → product-planner
```

### 🔧 Technical Feature
```
tech-spec-writer → api-designer → task-writer → doc-writer
```

## Quick Commands

### Invoke Specific Agent
```
Use [agent-name] to [task]
```

### Run Agents in Parallel
```
Use [agent-1] and [agent-2] in parallel to [task]
```

### Chain Agents
```
First use [agent-1], then use [agent-2] with those results
```

## File Locations

### Agents Directory
```
~/.claude/agents/
```

### List All Agents
```bash
ls ~/.claude/agents/
```

### Edit an Agent
```bash
code ~/.claude/agents/product-planner.md
```

## Troubleshooting

### Agents not working?
```bash
# 1. Check files exist
ls ~/.claude/agents/

# 2. Check permissions
chmod 644 ~/.claude/agents/*.md

# 3. Restart Claude Code
```

### Wrong agent triggered?
```
Be more specific: "Specifically use the task-writer agent..."
```

## Best Practices

### ✅ Do
- Provide context (user count, team size, constraints)
- Be specific about output format
- Chain agents for complex workflows
- Iterate on outputs

### ❌ Don't
- Use vague prompts ("help me plan")
- Skip context
- Use wrong agent for task
- Expect perfect output on first try

## Template Prompts

### Planning
```
"Use product-planner to plan [feature] for [product type].
Context: [user count], [team size], [constraints]"
```

### Writing Tickets
```
"Use task-writer to create a [platform] ticket for [feature/bug].
Include: [specific requirements]"
```

### Building MVP
```
"Use mvp-builder to help me build [product idea] MVP.
I know [tech skills], need it in [timeframe]"
```

### Documentation
```
"Use doc-writer to create [doc type] for [feature].
Audience: [user type], format: [style]"
```

## Need Help?

### See Examples
```
Read EXAMPLES.md for 30+ real-world usage examples
```

### Full Documentation
```
Read README.md for complete installation and usage guide
```

### Agent Details
```
Read individual .md files in ~/.claude/agents/ for detailed agent capabilities
```

---

**Print this page and keep it next to your desk! 📌**
