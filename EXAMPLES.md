# Claude Code Agent Usage Examples

Real-world examples of how to use each agent in your daily product management work.

## 🎯 product-planner

### Example 1: Planning a New Feature
```
Prompt:
"I want to add user authentication to my SaaS app. Use product-planner
to create a phased roadmap. We're a 2-person startup with limited resources."

Expected Output:
- Problem statement
- MVP phase (email/password only)
- V2 phase (OAuth, 2FA)
- Technical considerations
- Timeline estimates (S/M/L)
- Risks and dependencies
```

### Example 2: Prioritizing Backlog
```
Prompt:
"We have 3 feature requests: dark mode, export to PDF, and team permissions.
Use product-planner to help prioritize using RICE framework. Context: B2B SaaS,
100 customers, most valuable customers asking for team permissions."

Expected Output:
- RICE score for each feature
- Recommended priority order
- Justification for each
```

---

## 📝 task-writer

### Example 1: Creating a Developer Ticket
```
Prompt:
"Use task-writer to create a Jira ticket for adding a 'forgot password' feature.
Users should receive a reset link via email, link expires in 1 hour."

Expected Output:
- Ticket title
- User story
- Acceptance criteria (testable)
- Technical details (endpoint, email template)
- Edge cases (invalid email, expired link)
- Testing requirements
```

### Example 2: Bug Report Template
```
Prompt:
"Use task-writer to create a template for bug reports that developers can use."

Expected Output:
- Bug report template with fields:
  - Title
  - Description
  - Steps to reproduce
  - Expected vs actual behavior
  - Environment details
  - Screenshots
  - Severity level
```

---

## 🚀 mvp-builder

### Example 1: Quick Landing Page
```
Prompt:
"I need to validate if people want a tool for managing freelance invoices.
Use mvp-builder to help me create a landing page with email capture in <1 day.
I know basic HTML/CSS."

Expected Output:
- Tech stack: HTML + Tailwind + Carrd (no-code alternative)
- Email capture: Tally form → Zapier → Google Sheets
- Quick start code snippets
- Deployment: Netlify (free)
```

### Example 2: Choosing Tech Stack
```
Prompt:
"Building an MVP for a recipe sharing app. Need: user auth, image upload,
recipe CRUD. Use mvp-builder to recommend the fastest tech stack. I'm comfortable
with JavaScript."

Expected Output:
- Frontend: Next.js + shadcn/ui
- Backend: Supabase (BaaS - auth + database + storage)
- Why: Zero backend code needed, fast development
- Time estimate: 3-5 days for MVP
```

---

## 📊 market-fit-analyzer

### Example 1: Assessing PMF
```
Prompt:
"Use market-fit-analyzer to help evaluate our product-market fit.
Data: 500 users, 30% week-1 retention, 12% week-4 retention,
20% say 'very disappointed' if product went away. NPS: 35."

Expected Output:
- PMF Assessment: WEAK
- Evidence breakdown
- Red flags identified
- Recommendations: conduct user interviews, identify passionate segment
- What to measure next
```

### Example 2: Understanding User Segments
```
Prompt:
"We have 3 user types: freelancers (60%), agencies (30%), enterprises (10%).
Freelancers have 45% retention, agencies 70%, enterprises 85%.
Use market-fit-analyzer to determine who we should focus on."

Expected Output:
- Segment analysis
- Target segment recommendation: Agencies or Enterprises
- Reasoning (higher retention = better PMF)
- How to adapt product for that segment
```

---

## 📖 user-story-writer

### Example 1: Feature User Stories
```
Prompt:
"Use user-story-writer to create user stories for a 'team collaboration' feature.
Users should be able to invite team members, assign tasks, and comment on tasks."

Expected Output:
- Story 1: As a team admin, I want to invite members by email...
- Story 2: As a team member, I want to assign tasks to others...
- Story 3: As a team member, I want to comment on tasks...
- Each with: acceptance criteria, edge cases, priority
```

### Example 2: Epic Breakdown
```
Prompt:
"Break down the epic 'User Onboarding' into user stories using user-story-writer.
Target users are non-technical small business owners."

Expected Output:
- Story 1: Account creation
- Story 2: Email verification
- Story 3: Profile setup
- Story 4: First task completion
- Story 5: Tutorial walkthrough
- Prioritized as Must Have / Should Have / Nice to Have
```

---

## 🛠 tech-spec-writer

### Example 1: API Feature Spec
```
Prompt:
"Use tech-spec-writer to create a technical spec for a file upload feature.
Users can upload images (max 10MB), we'll resize them and store in cloud storage."

Expected Output:
- Architecture diagram
- API endpoints (POST /uploads)
- Database schema changes
- Third-party integration (AWS S3 or Cloudflare R2)
- Security considerations (file type validation, size limits)
- Implementation phases
```

### Example 2: Database Migration
```
Prompt:
"We need to add 'organization' model to support multi-tenant. Use tech-spec-writer
to document the database changes needed."

Expected Output:
- New schema: organizations table
- Modified schemas: add organization_id to existing tables
- Migration strategy (backwards compatible?)
- Rollback plan
- Performance considerations (indexes needed)
```

---

## 🏆 competitor-analyzer

### Example 1: Market Research
```
Prompt:
"Use competitor-analyzer to research Notion, Coda, and ClickUp.
Focus on pricing, target customers, and key differentiators."

Expected Output:
- Competitor matrix (features, pricing, target)
- Individual competitor profiles
- SWOT analysis
- Opportunities we can exploit
- Positioning recommendations
```

### Example 2: Pricing Strategy
```
Prompt:
"We're pricing our project management tool. Use competitor-analyzer to research
5 competitors' pricing and recommend our pricing tiers."

Expected Output:
- Competitor pricing analysis
- Market pricing range (low/avg/high)
- Recommendation: price at market rate or below
- Rationale for pricing strategy
```

---

## 📈 metrics-dashboard

### Example 1: Creating Metrics Dashboard
```
Prompt:
"Use metrics-dashboard to help me set up a product metrics dashboard.
We're a SaaS with freemium model. Currently tracking: sign-ups,
active users, conversions to paid."

Expected Output:
- Full metrics dashboard template
- Recommended metrics to add (retention, engagement, churn)
- How to calculate each metric
- Target benchmarks
- What tools to use (Mixpanel, Amplitude)
```

### Example 2: Analyzing Drop in Retention
```
Prompt:
"Our retention dropped from 40% to 28% week-over-week. Use metrics-dashboard
to help me diagnose the issue."

Expected Output:
- Cohort analysis approach
- Segment breakdown (which user types affected?)
- Checklist of potential causes
- Metrics to investigate
- Recommended experiments
```

---

## 📚 doc-writer

### Example 1: User Guide
```
Prompt:
"Use doc-writer to create a 'Getting Started' guide for our email marketing tool.
Target audience: small business owners, non-technical."

Expected Output:
- Guide structure
- Step-by-step instructions
- Screenshots placeholders
- Troubleshooting section
- Next steps / related articles
```

### Example 2: API Documentation
```
Prompt:
"Use doc-writer to document our webhooks feature. Include: how to set up,
events available, payload structure, and signature verification."

Expected Output:
- API documentation format
- Setup instructions
- Event types table
- Payload examples (JSON)
- Code samples for signature verification (multiple languages)
```

---

## 🔌 api-designer

### Example 1: RESTful API Design
```
Prompt:
"Use api-designer to design an API for managing blog posts (CRUD operations).
Include pagination, filtering by author, and search."

Expected Output:
- Resource: /v1/posts
- Endpoints: GET (list), GET/:id, POST, PATCH/:id, DELETE/:id
- Query parameters (page, limit, author, search)
- Request/response examples
- Error responses
- Rate limiting
```

### Example 2: Webhook Design
```
Prompt:
"We need to add webhooks so users can get notified when new orders arrive.
Use api-designer to design the webhook system."

Expected Output:
- Webhook registration endpoints
- Webhook events (order.created, order.updated)
- Payload structure
- Signature verification method
- Retry logic
- Testing guidance
```

---

## 🔄 Multi-Agent Workflows

### Workflow Example 1: New Feature (End-to-End)

```
Prompt:
"I want to add a 'comments' feature to our project management tool.
Let's go through the full process:

1. Use product-planner to create a feature plan
2. Use competitor-analyzer to see how others do comments
3. Use user-story-writer to write user stories
4. Use tech-spec-writer for technical specification
5. Use task-writer to create developer tickets
6. Use doc-writer to create user documentation"

This will give you a complete feature package ready for development.
```

### Workflow Example 2: MVP Launch

```
Prompt:
"Help me launch an MVP for a time-tracking app for freelancers:

1. Use market-fit-analyzer to validate the idea (research time-tracking market)
2. Use mvp-builder to choose tech stack and build core features
3. Use metrics-dashboard to set up analytics
4. Use doc-writer to create a quick start guide

Let's do these in sequence."
```

### Workflow Example 3: Product Audit

```
Prompt:
"Audit our product and help me prioritize next quarter:

1. Use metrics-dashboard to analyze current metrics
2. Use market-fit-analyzer to assess product-market fit
3. Use competitor-analyzer to see what competitors launched recently
4. Use product-planner to create a prioritized roadmap

Run the first 3 in parallel, then use results for product-planner."
```

---

## 🎓 Learning Examples

### For New PMs: End-to-End Feature Development

```
Day 1: Research
- competitor-analyzer: Research market
- market-fit-analyzer: Validate idea

Day 2: Planning
- product-planner: Create roadmap
- user-story-writer: Write stories

Day 3: Specification
- tech-spec-writer: Technical spec
- api-designer: API design (if needed)

Day 4: Execution
- task-writer: Create tickets
- doc-writer: Start documentation

Day 5: MVP
- mvp-builder: Build prototype
- metrics-dashboard: Set up tracking
```

### For Technical PMs: API-First Development

```
Step 1: Design
- api-designer: Design API endpoints
- tech-spec-writer: Technical specification

Step 2: Document
- doc-writer: API documentation
- user-story-writer: Integration stories

Step 3: Implement
- task-writer: Backend tickets
- task-writer: Frontend tickets
```

---

## 💡 Quick Tips

### Combine Context from Previous Responses
```
"Based on the feature plan from product-planner,
use task-writer to create tickets for the MVP phase only."
```

### Request Specific Formats
```
"Use task-writer to create a Linear ticket (not Jira)
with our custom fields: Priority, Effort, Impact."
```

### Iterate on Output
```
"The tech spec is too detailed. Use tech-spec-writer
to create a simplified version for a small team."
```

### Ask for Templates
```
"Use user-story-writer to create a template we can reuse
for all feature requests."
```

---

## 🚨 Common Mistakes to Avoid

### ❌ Too Vague
```
Bad: "Help me plan a feature"
Good: "Use product-planner to plan a real-time collaboration feature
for our document editor. We have 1,000 users and a 3-person dev team."
```

### ❌ Wrong Agent
```
Bad: Using mvp-builder for production code
Good: Use mvp-builder for rapid prototypes, then use tech-spec-writer
for production planning
```

### ❌ Skipping Context
```
Bad: "Create a ticket for this bug"
Good: "Use task-writer to create a ticket: users can't log in after
password reset. Error: 'Invalid token'. Affects 5% of users. Priority: High."
```

---

**Need more examples?** Just ask Claude:
```
"Show me more examples of using [agent-name] for [use case]"
```
