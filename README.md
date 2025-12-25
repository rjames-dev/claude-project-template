# Claude Code Project Template

> A comprehensive starter template for building projects with Claude Code using the PSB (Plan-Setup-Build) System.

This template is based on best practices from building dozens of Claude Code projects and includes all the essential documentation and setup files you need to get started quickly.

---

## What's Included

### Documentation Templates
- `project-spec.md` - Define what you're building and how
- `claude.md` - Your project's memory (always in context)
- `architecture.md` - System design and component interactions
- `changelog.md` - Track project evolution over time
- `project-status.md` - Current state and next steps
- `.env.example` - Environment variables template
- `postgres-setup.md` - PostgreSQL + Docker best practices guide

### Infrastructure Templates
- `docker-compose.yml` - PostgreSQL Docker setup (with pgvector option)

### Project Structure (Recommended)
```
your-project/
├── .claude/               # Claude Code configuration (optional but recommended)
│   ├── CLAUDE.md         # Auto-loaded context (alternative to root claude.md)
│   ├── commands/         # Custom slash commands
│   │   └── custom-cmd.md
│   └── settings.json     # File access rules, hooks config, security
├── docs/
│   ├── project-spec.md
│   ├── architecture.md
│   ├── changelog.md
│   ├── project-status.md
│   └── features/          # Optional feature-specific docs
│       ├── feature-1.md
│       └── feature-2.md
├── claude.md              # Root level (or use .claude/CLAUDE.md)
├── .env.example
├── .env                   # Your actual env file (gitignored)
└── [your code here]
```

---

## The PSB System

This template follows the **PSB (Plan-Setup-Build) System** - a three-phase approach to starting Claude Code projects:

### Phase 1: Plan
- Fill out `project-spec.md` with your product and engineering requirements
- Define your tech stack
- Set milestones

### Phase 2: Setup
- Customize `claude.md` for your project
- Set up environment variables (`.env`)
- Provision infrastructure (database, hosting, API keys)
- Install MCP servers for your tech stack
- Create project structure

### Phase 3: Build
- Use Claude Code to build features iteratively
- Always use plan mode for complex features
- Update documentation as you go
- Track progress in `project-status.md`

---

## Quick Start

### 1. Copy This Template

```bash
# Copy template to your new project
cp -r claude-project-template/ /path/to/your-new-project/
cd /path/to/your-new-project/
```

### 2. Plan Phase

**Fill out your project spec:**
```bash
# Open and customize project-spec.md
# Define:
# - Who you're building for
# - What problems you're solving
# - What features you need
# - Your tech stack
```

**Ask Claude for help:**
```
I'm starting a new project. I've filled out my project-spec.md with my requirements.
Can you review it and help me refine my tech stack choices?
```

### 3. Setup Phase

**Create your environment:**
```bash
# Copy environment template
cp .env.example .env

# Fill in your actual values
# (Ask Claude to help generate the .env based on your project spec)
```

**Customize claude.md:**
```bash
# Update claude.md with:
# - Your project name and goals
# - Your chosen tech stack
# - Your folder structure
# - Your code style preferences
```

**Ask Claude to help:**
```
Based on my project-spec.md, can you help me customize my claude.md file
with the appropriate tech stack, folder structure, and development guidelines?
```

**Set up infrastructure:**
- Create your database
- Set up hosting accounts
- Generate API keys
- Configure MCP servers

**PostgreSQL Setup** (Recommended):
```bash
# Start PostgreSQL with Docker
docker-compose up -d

# Install PostgreSQL MCP for Claude Code
claude mcp add --transport stdio db -- npx -y @bytebase/dbhub \
  --dsn "postgresql://postgres:postgres@localhost:5432/myapp"

# For AI/Vector features, see postgres-setup.md for pgvector configuration
```

📖 **See `postgres-setup.md` for complete PostgreSQL setup guide**

**Recommended MCP Servers** (based on your stack):
- **PostgreSQL**: `@bytebase/dbhub` (schema development, queries, migrations)
- **MongoDB**: MongoDB MCP
- **Supabase**: Supabase MCP
- **Web Apps**: Playwright or Puppeteer MCP for testing
- **Deployment**: Vercel MCP (if using Vercel)
- **Analytics**: Mixpanel MCP (if using analytics)
- **Project Management**: Linear MCP (if using Linear)

### 4. Build Phase

**Start building with Claude:**
```
I'm ready to start building. Based on my project-spec.md,
please help me build milestone 1 of my project.
Use plan mode to break down the work.
```

**Remember:**
- Use plan mode for non-trivial features
- Update docs as you build (architecture, changelog, status)
- Update `project-status.md` at the end of each session
- Commit regularly with clear commit messages

---

## How to Use Each File

### `project-spec.md`
**When to use**: Start of project, when planning new major features

**Update frequency**: Beginning, then when requirements change

Fill this out BEFORE you start coding. Be specific about:
- Your target users
- Problems you're solving
- Exact features needed
- Complete tech stack

### `claude.md`
**When to use**: Always (it's always in context)

**Update frequency**: After major changes to architecture or workflows

This is Claude's "memory" of your project. Keep it:
- Concise (don't bloat it)
- Up-to-date with current architecture
- Focused on essential information
- Linking to other docs (don't duplicate)

### `architecture.md`
**When to use**: After setting up initial architecture, after big features

**Update frequency**: After major architectural changes

Document:
- How your system works
- Component interactions
- Data flow
- External integrations

### `changelog.md`
**When to use**: After completing features, fixing bugs, making changes

**Update frequency**: Weekly, monthly, or at release milestones

Track:
- What was added
- What changed
- What was fixed
- Version history

### `project-status.md`
**When to use**: End of every work session

**Update frequency**: Every session (most frequently updated)

Document:
- What you accomplished
- What you're working on
- What's next
- Current blockers
- Context for picking up later

This is especially valuable if you:
- Work in bursts
- Take breaks between sessions
- Switch between multiple projects

---

## Best Practices

### Documentation
- ✅ Update `project-status.md` at end of every session
- ✅ Keep `claude.md` concise and current
- ✅ Link to other docs instead of duplicating content
- ✅ Update `architecture.md` after big changes
- ✅ Track changes in `changelog.md`

### Planning
- ✅ Fill out project spec BEFORE coding
- ✅ Be explicit about tech stack choices
- ✅ Define clear milestones
- ✅ Use plan mode for complex features
- ❌ Don't start freestyle prompting without planning

### Setup
- ✅ Provision all infrastructure upfront
- ✅ Set up environment variables before building
- ✅ Install relevant MCP servers for your stack
- ✅ Create a clear folder structure
- ❌ Don't skip the setup phase

### Building
- ✅ Use plan mode liberally
- ✅ Build iteratively (v1, then improve)
- ✅ Update docs as you build
- ✅ Test as you go
- ❌ Don't build everything at once
- ❌ Don't skip documentation

---

## Tips from the Experts

### Most Common Mistakes
1. **Not using plan mode enough** - Use it for non-trivial features
2. **Skipping the planning phase** - Planning saves time later
3. **Not specifying tech stack** - Claude will make random choices
4. **Bloating claude.md** - Keep it focused, link to other docs
5. **Not updating project-status.md** - Makes it hard to resume work

### Productivity Hacks
1. **Always provision infrastructure first** - Claude can move faster
2. **Use project-status.md religiously** - Especially for burst work
3. **Link docs in claude.md** - Don't duplicate content
4. **Set up MCPs for your stack** - Automate repetitive tasks
5. **Build v1 first** - Iterate and improve later

### Workflow for New Features
1. **Research** (optional) - Ask Claude for research report
2. **Plan** (required) - Use plan mode to break down work
3. **Implement** - Build the feature
4. **Test** - Verify functionality
5. **Document** - Update architecture, changelog, status

---

## Customization

This template is a starting point. Customize it based on:
- Your project type (web app, CLI tool, library, etc.)
- Your tech stack
- Your team size
- Your workflow preferences

**Common Customizations:**
- Add more feature docs in `docs/features/`
- Add API documentation
- Add testing documentation
- Add deployment guides
- Add contributing guidelines (for teams)

---

## Integration with claude-memory

This template works powerfully alongside [claude-memory](https://github.com/rjames-dev/claude-memory) to provide complete project intelligence across sessions.

### What claude-memory Adds

**Template provides (current project):**
- ✅ Current project structure and status (`claude.md`, `project-status.md`)
- ✅ What we're building and how (`project-spec.md`, `architecture.md`)
- ✅ Session-to-session continuity

**claude-memory provides (historical knowledge):**
- ✅ Full conversation history with searchable content
- ✅ Implementation details and decision rationale
- ✅ Cross-project knowledge retrieval
- ✅ Code snippets and tool results from past sessions
- ✅ Query-able development timeline

**Together = Complete Development Context:**
```
Template Docs          claude-memory         Result
━━━━━━━━━━━━━━━━      ━━━━━━━━━━━━━━━      ━━━━━━━━━━━━━━━━
"Current state"    +   "Why we did this"  =  Full context
"What to build"    +   "How we solved X"  =  Informed decisions
"Where we are"     +   "Past discussions" =  No context loss
```

### Setup

**1. Install claude-memory:**
```bash
# Clone and set up claude-memory
cd ~/Code  # Or your preferred location
git clone https://github.com/rjames-dev/claude-memory.git
cd claude-memory

# Follow installation instructions
# See: https://github.com/rjames-dev/claude-memory#quick-start
```

**2. Add to your project's `claude.md`:**
```markdown
## Memory System

This project uses [claude-memory](https://github.com/rjames-dev/claude-memory)
for conversation persistence and historical knowledge retrieval.

**Query past decisions:**
- "What did we discuss about authentication?"
- "How did we solve the rate limiting issue?"
- "Show me the code we wrote for email validation"

**MCP Tools available:**
- `search_memory` - High-level context search
- `search_raw_messages` - Find exact code and discussions
- `get_timeline` - View project timeline
- `get_snapshot` - Retrieve specific session details
```

### Daily Workflow with claude-memory

**Session Start:**
1. ✅ Read `project-status.md` → Where you left off
2. ✅ Read `claude.md` → Current project context
3. ✅ Query claude-memory if needed → Past decisions and rationale
4. ✅ Start building with full context

**During Session:**
- Use template docs for current architecture
- Query claude-memory for "how did we solve X?"
- Update `architecture.md` when system changes
- Test and iterate

**Session End:**
1. ✅ Update `project-status.md` with progress and next steps
2. ✅ Commit changes to git
3. ✅ Let claude-memory auto-capture (via PreCompact hook)
   - OR manually: `/mem-capture` for important sessions

### Example Queries

**Using the Template:**
```
Claude: "What's our current architecture?"
→ Reads architecture.md (current state)

Claude: "What should I work on next?"
→ Reads project-status.md (session continuity)
```

**Using claude-memory:**
```
You: "Why did we choose PostgreSQL over MongoDB?"
Claude: search_memory("database choice PostgreSQL MongoDB")
→ Finds discussion with full rationale

You: "Show me the exact SQL query we used for user stats"
Claude: search_raw_messages("SELECT users stats")
→ Returns the exact code snippet

You: "What work have we done in the last two weeks?"
Claude: get_timeline(project_path="Code/myproject", limit=10)
→ Shows chronological snapshot history
```

### Token Efficiency Benefits

**Without claude-memory:**
```
You: "How did we implement rate limiting?"
Claude:
  1. Grep files for "rate limit" (~2,000 tokens)
  2. Read 3-4 files (~8,000 tokens)
  3. Search more (~3,000 tokens)
  Total: ~13,000 tokens
```

**With claude-memory:**
```
You: "How did we implement rate limiting?"
Claude: search_raw_messages("rate limiting implementation")
  → Finds exact conversation with code (~1,500 tokens)
  Total: ~1,500 tokens

Savings: 89% reduction
```

### When to Use Each System

| Need | Use | Why |
|------|-----|-----|
| Current architecture | `architecture.md` | Up-to-date system design |
| Where we left off | `project-status.md` | Last session context |
| Project goals | `project-spec.md` | Requirements and milestones |
| Why we made decision X | `search_memory()` | Historical rationale |
| Exact code snippet | `search_raw_messages()` | Precise retrieval |
| Project timeline | `get_timeline()` | Historical progression |

### Best Practices

**Document in Template:**
- ✅ Current state (what IS)
- ✅ Plans (what WILL BE)
- ✅ Architecture (how it WORKS)

**Capture in claude-memory:**
- ✅ Decisions and rationale (WHY)
- ✅ Implementation discussions (HOW we built it)
- ✅ Problem-solving conversations (debugging, optimization)
- ✅ Code snippets and exact solutions

**Update Frequency:**
```
High →  project-status.md (every session)
        claude-memory captures (auto via hooks)

Med  →  architecture.md (major changes)
        changelog.md (releases, features)

Low  →  project-spec.md (requirements change)
        claude.md (architecture shifts)
```

### Advanced: Cross-Project Learning

claude-memory enables learning across ALL your projects:

```
Current project: E-commerce site
Past project: SaaS dashboard

You: "How did we handle Stripe webhooks in past projects?"
Claude: search_memory("Stripe webhooks implementation")
→ Finds solutions from past projects
→ Apply learnings to current project

Result: Don't repeat work, leverage past solutions
```

### Setup Checklist

- [ ] Install claude-memory system
- [ ] Configure auto-capture hooks (PreCompact/PostCompact)
- [ ] Add memory system section to your `claude.md`
- [ ] Test queries: `search_memory("test")`
- [ ] Verify captures appear in timeline: `get_timeline()`
- [ ] Update `project-status.md` to mention memory system usage

### Learn More

- **claude-memory Setup:** https://github.com/rjames-dev/claude-memory
- **SQL Query Tutorial:** [claude-memory/tutorials/sql-query-with-llm-formatting.md](https://github.com/rjames-dev/claude-memory/blob/main/tutorials/sql-query-with-llm-formatting.md)
- **Token Efficiency:** See Phase 8 documentation (89% token reduction)

---

## .claude/ Directory Configuration

The `.claude/` directory provides advanced Claude Code configuration for your project. While optional, it's highly recommended for professional projects.

### Directory Structure

```
your-project/
├── .claude/
│   ├── CLAUDE.md          # Auto-loaded project context
│   ├── commands/          # Custom slash commands
│   │   ├── deploy.md     # Example: /deploy command
│   │   └── test-db.md    # Example: /test-db command
│   └── settings.json      # Security, hooks, file access
```

### Files Explained

#### `CLAUDE.md` (Auto-loaded Context)

**Purpose:** Project context that Claude automatically loads at session start.

**vs. root `claude.md`:**
- `.claude/CLAUDE.md` → Auto-loaded by Claude Code (recommended)
- `claude.md` (root) → Requires manual reference

**What to include:**
```markdown
# Project Name

## Tech Stack
- Framework: Next.js 14
- Database: PostgreSQL (via Docker)
- ORM: Prisma
- Auth: NextAuth.js

## Folder Structure
src/
├── app/       # Next.js app router
├── components/ # React components
└── lib/       # Utilities, db, auth

## Code Style
- TypeScript strict mode
- Functional components only
- Tailwind for styling

## Key Commands
- Dev: npm run dev
- Build: npm run build
- DB migrate: npm run db:migrate
```

**Best practices:**
- ✅ Keep it concise (1-2 pages max)
- ✅ Update after major architectural changes
- ✅ Link to detailed docs (don't duplicate)
- ❌ Don't bloat with implementation details

#### `commands/` (Custom Slash Commands)

**Purpose:** Create project-specific slash commands for common tasks.

**Example: `/deploy` command** (`commands/deploy.md`):
````markdown
**Description:**
Deploy the application to production

**Prerequisites:**
- Environment variables configured
- Tests passing
- Clean git state

**Execute:**
```bash
npm run build && npm run deploy:prod
```

**Post-deployment:**
- Verify deployment at https://myapp.com
- Check error logs
- Notify team
````

**Example: `/test-db` command** (`commands/test-db.md`):
````markdown
**Description:**
Test database connection and run migrations

**Execute:**
```bash
docker-compose up -d db
npm run db:migrate
npm run db:seed
npm test -- db.test.ts
```
````

**Installation:**
```bash
# Commands in .claude/commands/ are automatically available
# Use them with: /deploy, /test-db, etc.
```

#### `settings.json` (Security & Configuration)

**Purpose:** Control file access, hooks, and security settings.

**Example configuration:**
```json
{
  "allowedFileExtensions": [".ts", ".tsx", ".js", ".json", ".md"],
  "blockedPaths": [
    ".env",
    ".env.local",
    "node_modules/",
    "secrets/"
  ],
  "hooks": {
    "preCompact": "~/.claude/hooks/auto-capture.sh",
    "postCompact": null
  },
  "fileAccessRules": {
    "deny": {
      "read": [".env", ".env.*", "*.key", "*.pem"],
      "write": ["package-lock.json", "pnpm-lock.yaml"]
    }
  }
}
```

**Key settings:**

**File Access Control:**
```json
{
  "fileAccessRules": {
    "deny": {
      "read": [".env", "secrets/*"],    // Prevent reading secrets
      "write": ["package-lock.json"]    // Prevent accidental overwrites
    }
  }
}
```

**Hooks Integration:**
```json
{
  "hooks": {
    "preCompact": "~/.claude/hooks/auto-capture.sh",  // claude-memory auto-capture
    "postCompact": null
  }
}
```

**Security patterns:**
- Deny read: `.env`, `.env.*`, `*.key`, `*.pem`, `secrets/`
- Deny write: Lock files, critical configs
- Allow only necessary file types

### When to Use .claude/

**Use `.claude/` directory when:**
- ✅ You have project-specific commands to create
- ✅ You need file access restrictions
- ✅ You want auto-loaded context (CLAUDE.md)
- ✅ You use hooks (claude-memory integration)
- ✅ You have security requirements

**Skip `.claude/` if:**
- ❌ Simple project with minimal config needs
- ❌ You prefer root-level `claude.md` (manual reference)

### Setup Example

**Create .claude/ structure:**
```bash
cd your-project

# Create directory structure
mkdir -p .claude/commands

# Create auto-loaded context
cat > .claude/CLAUDE.md << 'EOF'
# My Project

## Tech Stack
- Next.js 14 + TypeScript
- PostgreSQL + Prisma
- Tailwind CSS

## Key Commands
- Dev: npm run dev
- Test: npm test
- Build: npm run build
EOF

# Create security settings
cat > .claude/settings.json << 'EOF'
{
  "fileAccessRules": {
    "deny": {
      "read": [".env", ".env.*", "*.key"],
      "write": ["package-lock.json"]
    }
  }
}
EOF

# Create custom deploy command
cat > .claude/commands/deploy.md << 'EOF'
**Description:** Deploy to production

**Execute:**
```bash
npm run build && npm run deploy:prod
```
EOF
```

### Integration with claude-memory

**Hooks configuration for auto-capture:**

`.claude/settings.json`:
```json
{
  "hooks": {
    "preCompact": "~/.claude/hooks/claude-memory-capture.sh"
  },
  "fileAccessRules": {
    "deny": {
      "read": [".env", ".env.*"]
    }
  }
}
```

This automatically captures conversations to claude-memory before context compaction.

### Best Practices

**CLAUDE.md:**
- Keep concise (1-2 pages)
- Update with architecture changes
- Link to detailed docs

**commands/:**
- Create for repetitive tasks
- Include prerequisites
- Test commands before committing

**settings.json:**
- Always deny `.env` file access
- Protect lock files from writes
- Configure hooks for claude-memory

### Example Projects

**Web App (.claude/ structure):**
```
.claude/
├── CLAUDE.md              # Next.js + Prisma context
├── commands/
│   ├── migrate.md        # Database migrations
│   ├── deploy.md         # Production deployment
│   └── test-e2e.md       # End-to-end tests
└── settings.json         # Security rules + hooks
```

**CLI Tool (.claude/ structure):**
```
.claude/
├── CLAUDE.md              # CLI architecture
├── commands/
│   ├── build.md          # Build for all platforms
│   └── publish.md        # Publish to npm
└── settings.json         # Minimal config
```

---

## MCP Servers Reference

### Essential MCP Servers

**🧠 Development Intelligence** (Recommended for all projects):
- **claude-memory**: Conversation history and decision search
  - Installation: https://github.com/rjames-dev/claude-memory
  - What it does: Persistent memory across sessions, searchable history, 89% token reduction
  - When to use: Every project - captures context, decisions, and code discussions
  ```bash
  # See installation guide at:
  # https://github.com/rjames-dev/claude-memory#quick-start
  ```

### By Tech Stack

**Database**:
- **PostgreSQL**: `@bytebase/dbhub`
  ```bash
  claude mcp add --transport stdio db -- npx -y @bytebase/dbhub \
    --dsn "postgresql://postgres:postgres@localhost:5432/myapp"
  ```
- MongoDB: `@modelcontextprotocol/server-mongodb`
- Supabase: Supabase MCP

**Web Development**:
- Playwright: Playwright MCP (browser testing)
- Puppeteer: Puppeteer MCP (browser automation)

**Deployment**:
- Vercel: Vercel MCP

**Analytics & Monitoring**:
- Mixpanel: Mixpanel MCP

**Project Management**:
- Linear: Linear MCP
- GitHub: GitHub MCP

### Recommended Combinations

**Full Stack Web App:**
```bash
# Database operations
claude mcp add --transport stdio db -- npx -y @bytebase/dbhub \
  --dsn "postgresql://postgres:postgres@localhost:5432/myapp"

# Conversation persistence (install separately)
# See: https://github.com/rjames-dev/claude-memory

# Browser testing
claude mcp add playwright
```

**Data-Intensive Project:**
```bash
# PostgreSQL MCP + claude-memory
# Combine schema development with decision history
# See postgres-setup.md for complete guide
```

### MCP Server Comparison

| Server | Purpose | When to Use | Token Impact |
|--------|---------|-------------|--------------|
| **claude-memory** | Historical context | All projects | 75-89% reduction |
| **PostgreSQL MCP** | Database development | DB-backed apps | Direct operations |
| **Playwright MCP** | Browser testing | Web apps | Automated testing |
| **GitHub MCP** | Repository operations | Open source | Issue/PR management |

### Installation Tips

**General pattern:**
```bash
# Most MCP servers follow this pattern:
claude mcp add --transport stdio <name> -- npx -y <package> [options]

# Examples:
claude mcp add --transport stdio db -- npx -y @bytebase/dbhub --dsn "..."
claude mcp add playwright
```

**Verify installation:**
```bash
claude mcp list
```

### Learning More

- **MCP Documentation**: https://github.com/modelcontextprotocol/servers
- **claude-memory Setup**: https://github.com/rjames-dev/claude-memory
- **PostgreSQL Integration**: See `postgres-setup.md`

---

## Folder Structure Recommendations

### Web Application (Next.js example)
```
project/
├── src/
│   ├── app/              # Next.js app directory
│   ├── components/       # React components
│   ├── lib/             # Utilities, db, auth
│   └── types/           # TypeScript types
├── docs/                # All documentation
├── public/              # Static assets
├── tests/               # Test files
├── claude.md
└── .env.example
```

### CLI Tool (Node.js example)
```
project/
├── src/
│   ├── commands/        # CLI commands
│   ├── utils/           # Utilities
│   └── index.ts        # Entry point
├── docs/
├── tests/
├── claude.md
└── .env.example
```

### Python Project
```
project/
├── src/
│   ├── package_name/
│   │   ├── __init__.py
│   │   └── main.py
│   └── tests/
├── docs/
├── claude.md
└── .env.example
```

---

## Additional Resources

### PSB System Deep Dive
- Phase 1 (Plan): Define requirements and tech stack
- Phase 2 (Setup): Create docs, provision infrastructure, configure tools
- Phase 3 (Build): Implement features using plan mode

### Recommended Tools
- **Claude Code**: The AI pair programmer
- **GitHub**: Version control
- **MCP Servers**: Extend Claude's capabilities
- **Vercel/Railway**: Hosting platforms

### Learning Resources
- Claude Code Documentation
- MCP Server Registry
- Your project's specific tech stack docs

---

## Getting Help

When working with Claude Code:
- Reference your `claude.md` - it's always in context
- Point to specific docs: "See docs/architecture.md for system design"
- Use plan mode for complex features
- Update `project-status.md` to help Claude understand current state

---

## License

This template is provided as-is for your use. Customize it however you like!

---

## Credits

Based on the PSB (Plan-Setup-Build) System for Claude Code projects.
Template created to help developers start projects the right way from day one.

---

**Ready to start building?**

1. Copy this template
2. Fill out `project-spec.md`
3. Customize `claude.md`
4. Start building with Claude Code!

Good luck with your project! 🚀
