# Claude.md - Project Memory

> This file is always included in context for every Claude Code chat.
> Keep it concise and focused on essential information.
> Link to other files instead of duplicating content.

---

## Project Overview

**Project Name**: [Your Project Name]
**Purpose**: [One sentence description]
**Current Phase**: [Planning / Setup / Building / Maintenance]

---

## Project Goals

[2-3 sentences about what you're building and why]

**Key Objectives**:
1. [Primary goal]
2. [Secondary goal]
3. [Tertiary goal]

---

## Architecture Overview

### Tech Stack
- **Frontend**: [Framework, styling, UI library]
- **Backend**: [Language, framework, API type]
- **Database**: [Type, ORM]
- **Hosting**: [Where it's deployed]
- **Auth**: [Authentication provider]

### Project Structure
```
/
├── src/
│   ├── app/            # [Description]
│   ├── components/     # [Description]
│   ├── lib/           # [Description]
│   └── utils/         # [Description]
├── docs/              # Documentation files
├── tests/             # Test files
└── public/            # Static assets
```

[Customize based on your actual folder structure]

---

## Design Guidelines

### Code Style
- [Language style guide, e.g., "Follow TypeScript strict mode"]
- [Naming conventions]
- [File organization principles]

### UI/UX Principles
- [Design system or style guide]
- [Component patterns to follow]
- [Accessibility requirements]

### Code Quality Standards
- [Testing requirements]
- [Error handling approach]
- [Logging/monitoring practices]

---

## Important Files & Context

> Link to files with important context rather than duplicating content here

- **Project Spec**: See `docs/project-spec.md` for full requirements and milestones
- **Architecture**: See `docs/architecture.md` for system design and component interactions
- **Status**: See `docs/project-status.md` for current progress and next steps
- **Changelog**: See `docs/changelog.md` for project history

### Feature Documentation
- **[Feature 1]**: See `docs/features/feature-1.md`
- **[Feature 2]**: See `docs/features/feature-2.md`

---

## Development Workflow

### Before Starting Work
1. Check `docs/project-status.md` for current state
2. Review relevant feature docs
3. Use plan mode for non-trivial changes

### When Building Features
1. **Research**: Create research report if needed
2. **Plan**: Always use plan mode for complex features
3. **Implement**: Follow the code style guidelines
4. **Test**: Write tests, verify functionality
5. **Document**: Update relevant docs (architecture, changelog, status)

### Git Workflow
- [Branch naming convention]
- [Commit message format]
- [PR process if applicable]

---

## Key Commands

### Development
```bash
# Start development server
[command]

# Run tests
[command]

# Run linter
[command]

# Build for production
[command]
```

### Database
```bash
# Run migrations
[command]

# Seed database
[command]

# Reset database
[command]
```

---

## Environment Variables

See `.env.example` for all required environment variables.

**Critical Variables**:
- `DATABASE_URL`: [What it's for]
- `API_KEY`: [What it's for]
- `AUTH_SECRET`: [What it's for]

---

## Common Patterns

### [Pattern 1: e.g., API Routes]
[Brief description of how to implement/use this pattern]

### [Pattern 2: e.g., Database Queries]
[Brief description of how to implement/use this pattern]

### [Pattern 3: e.g., Component Structure]
[Brief description of how to implement/use this pattern]

---

## Things to Avoid

- ❌ [Anti-pattern 1]
- ❌ [Anti-pattern 2]
- ❌ [Anti-pattern 3]

---

## External Resources

- [API Documentation]
- [Design System]
- [Third-party services docs]
