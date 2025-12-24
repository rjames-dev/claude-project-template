# Project Spec

## Project Overview
**Project Name**: [Your Project Name]
**Created**: [Date]
**Last Updated**: [Date]

---

## Product Requirements (What & Why)

### Who is this for?
[Describe your target user/audience. Are you building for yourself, a specific user group, or a broader market?]

### What problems does it solve?
[List the key problems or pain points this project addresses]
- Problem 1:
- Problem 2:
- Problem 3:

### What should the product do?
[Describe the core functionality and features from a user perspective. Be specific about how problems are solved.]

#### Core Features (v1)
1. **Feature 1**: [Description]
   - User can...
   - Expected behavior...

2. **Feature 2**: [Description]
   - User can...
   - Expected behavior...

3. **Feature 3**: [Description]
   - User can...
   - Expected behavior...

#### Future Features (v2+)
- Feature idea 1
- Feature idea 2
- Feature idea 3

---

## Engineering Requirements (How)

### Tech Stack

#### Frontend
- **Framework**: [e.g., Next.js, React, Vue]
- **Styling**: [e.g., Tailwind CSS, styled-components]
- **UI Library**: [e.g., shadcn/ui, Material-UI, or none]
- **State Management**: [e.g., React Context, Redux, Zustand]

#### Backend
- **Language**: [e.g., TypeScript, Python, Go]
- **Framework**: [e.g., Next.js API routes, Express, FastAPI]
- **API Type**: [REST, GraphQL, tRPC]

#### Database
- **Type**: [e.g., PostgreSQL (recommended), MongoDB, Supabase]
- **ORM/Query Builder**: [e.g., Prisma, Drizzle, Mongoose]
- **Local Development**: [Docker Compose (see docker-compose.yml)]
- **Vector Search**: [pgvector if using AI/embeddings features]

💡 **Tip**: This template includes PostgreSQL + Docker setup. See `postgres-setup.md` for complete guide.

#### Hosting & Infrastructure
- **Frontend Hosting**: [e.g., Vercel, Netlify, AWS]
- **Backend Hosting**: [e.g., Vercel, Railway, Render]
- **Database Hosting**: [e.g., Supabase, Railway, Neon (PostgreSQL), MongoDB Atlas]

#### Authentication
- **Provider**: [e.g., Clerk, Auth0, Supabase Auth, NextAuth]

#### Other Services
- **Email**: [e.g., Resend, SendGrid]
- **File Storage**: [e.g., AWS S3, Cloudinary, Supabase Storage]
- **Analytics**: [e.g., Mixpanel, PostHog, Plausible]
- **Error Tracking**: [e.g., Sentry]

### Architecture Approach
[Describe the overall architecture: monolith, microservices, serverless, etc.]

### Key Technical Decisions
1. **Decision**: [e.g., "Using server components for improved performance"]
   - Rationale: [Why this decision was made]

2. **Decision**: [e.g., "Using tRPC for type-safe APIs"]
   - Rationale: [Why this decision was made]

---

## Project Milestones

### Milestone 1: MVP
**Goal**: [What should be working?]
**Features**:
- [ ] Feature 1
- [ ] Feature 2
- [ ] Feature 3

### Milestone 2: [Name]
**Goal**: [What should be working?]
**Features**:
- [ ] Feature 4
- [ ] Feature 5

### Milestone 3: [Name]
**Goal**: [What should be working?]
**Features**:
- [ ] Feature 6
- [ ] Feature 7

---

## Notes & Considerations

### Known Constraints
- [Any budget, time, or technical constraints]

### Open Questions
- [ ] Question 1?
- [ ] Question 2?

### References
- [Links to inspiration, similar products, documentation, etc.]
