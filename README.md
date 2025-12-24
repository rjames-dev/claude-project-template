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
├── docs/
│   ├── project-spec.md
│   ├── architecture.md
│   ├── changelog.md
│   ├── project-status.md
│   └── features/          # Optional feature-specific docs
│       ├── feature-1.md
│       └── feature-2.md
├── claude.md              # Root level - always in context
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

## MCP Servers Reference

### Recommended by Tech Stack

**Database**:
- MongoDB: `@modelcontextprotocol/server-mongodb`
- Supabase: Supabase MCP
- PostgreSQL: PostgreSQL MCP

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

Install with:
```bash
# Follow docs for specific MCP server
# Usually just a one-line install command
```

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
