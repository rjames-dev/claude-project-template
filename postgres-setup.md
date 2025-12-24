# PostgreSQL Setup Guide

> Best practices for using PostgreSQL with Docker in Claude Code projects

This guide covers setting up PostgreSQL with Docker and integrating it with Claude Code using MCP servers for enhanced schema development and database management.

---

## Quick Start

### 1. Start PostgreSQL with Docker

```bash
# Start PostgreSQL (and optionally pgAdmin)
docker-compose up -d

# Verify it's running
docker-compose ps

# View logs
docker-compose logs -f postgres
```

### 2. Set Up Environment Variables

```bash
# Copy the example environment file
cp .env.example .env

# The default PostgreSQL configuration works out of the box:
# DATABASE_URL=postgresql://postgres:postgres@localhost:5432/myapp
```

### 3. Connect Claude Code to PostgreSQL (MCP)

```bash
# Install the PostgreSQL MCP server
claude mcp add --transport stdio db -- npx -y @bytebase/dbhub \
  --dsn "postgresql://postgres:postgres@localhost:5432/myapp"

# Verify it's working
claude mcp list
```

Now Claude Code can help you with:
- Schema design and development
- Database introspection
- Writing and optimizing queries
- Creating migrations

---

## PostgreSQL MCP Capabilities

Once the MCP is installed, you can ask Claude:

### Schema Development
```
"Show me the current database schema"
"Create a users table with email, password_hash, and timestamps"
"Add an index on the email column of the users table"
"What's the schema for the orders table?"
```

### Migrations
```
"Generate a migration to add a 'role' column to users"
"Create a migration that adds foreign key constraints"
"Show me how to rename the 'username' column to 'email'"
```

### Query Building
```
"Write a query to find all users created in the last 30 days"
"Show me how to join users and orders tables"
"Optimize this query: SELECT * FROM users WHERE email LIKE '%@gmail.com'"
```

### Database Introspection
```
"What tables exist in the database?"
"Show me all indexes on the posts table"
"What are the foreign key relationships in the schema?"
```

---

## Docker Compose Configuration

The included `docker-compose.yml` provides:

### PostgreSQL Service
- **Image**: `postgres:16-alpine` (latest stable, small footprint)
- **Port**: 5432 (configurable via `.env`)
- **Data Persistence**: Docker volume `postgres_data`
- **Health Checks**: Automatic readiness detection

### PostgreSQL with pgvector (For AI/Embeddings)

If you need vector similarity search for AI applications (embeddings, RAG, semantic search), use the `pgvector` image instead:

**Update docker-compose.yml:**
```yaml
postgres:
  # Replace with pgvector-enabled image
  image: pgvector/pgvector:pg16
  # OR use the ankane version
  # image: ankane/pgvector:latest
```

**Enable the extension:**
```sql
-- Run this once to enable pgvector
CREATE EXTENSION IF NOT EXISTS vector;
```

**Use with Claude:**
```
"Create a table to store document embeddings with pgvector"
"Generate a query to find similar documents using cosine similarity"
"Add a vector column to the documents table for storing OpenAI embeddings"
```

**Common pgvector use cases:**
- Storing OpenAI/Claude embeddings
- Semantic search over documents
- RAG (Retrieval-Augmented Generation) systems
- Recommendation engines
- Image similarity search

### Optional: pgAdmin
Uncomment the `pgadmin` service in `docker-compose.yml` for a web UI:
- **URL**: http://localhost:5050
- **Login**: admin@admin.com / admin (change in production!)
- **Purpose**: Visual database management, query builder, schema designer

---

## Common Commands

### Docker Operations
```bash
# Start services
docker-compose up -d

# Stop services
docker-compose down

# Restart services
docker-compose restart postgres

# View logs
docker-compose logs -f postgres

# Stop and remove volumes (WARNING: deletes all data)
docker-compose down -v
```

### Database Access
```bash
# Access PostgreSQL CLI (psql)
docker-compose exec postgres psql -U postgres -d myapp

# Run SQL from command line
docker-compose exec postgres psql -U postgres -d myapp -c "SELECT * FROM users;"

# Execute SQL file
docker-compose exec -T postgres psql -U postgres -d myapp < schema.sql
```

### Backup & Restore
```bash
# Backup database
docker-compose exec postgres pg_dump -U postgres myapp > backup_$(date +%Y%m%d).sql

# Restore database
docker-compose exec -T postgres psql -U postgres myapp < backup_20231215.sql

# Backup with compression
docker-compose exec postgres pg_dump -U postgres -Fc myapp > backup.dump

# Restore compressed backup
docker-compose exec -T postgres pg_restore -U postgres -d myapp < backup.dump
```

---

## PostgreSQL Best Practices

### Schema Design with Claude

1. **Use Plan Mode for Schema Changes**
   ```
   Claude, I want to add user authentication to my app.
   Can you use plan mode to design the database schema?
   ```

2. **Ask for Migration Scripts**
   ```
   Generate a migration script to add these tables:
   - users (id, email, password_hash, created_at)
   - sessions (id, user_id, token, expires_at)
   ```

3. **Request Index Recommendations**
   ```
   Review my schema and suggest which columns should be indexed
   for optimal query performance.
   ```

### AI/Vector Search with pgvector

If building AI-powered features:

```
"Design a schema for storing document embeddings using pgvector"
"Create a similarity search query using cosine distance"
"Add a vector index (IVFFlat) to improve embedding search performance"
"Generate a migration to add pgvector extension and embedding columns"
```

**Example pgvector table:**
```sql
CREATE TABLE documents (
  id SERIAL PRIMARY KEY,
  content TEXT,
  embedding vector(1536),  -- OpenAI ada-002 dimension
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Add index for fast similarity search
CREATE INDEX ON documents USING ivfflat (embedding vector_cosine_ops);
```

### Database Workflow

#### Development Flow
1. Start with `docker-compose up -d`
2. Use Claude Code with MCP to design schema
3. Have Claude generate migration files
4. Test migrations locally
5. Commit migration files to git
6. Deploy to production

#### Schema Migration Strategy
```
/migrations/
├── 001_initial_schema.sql
├── 002_add_users_table.sql
├── 003_add_posts_table.sql
├── 004_add_pgvector_extension.sql
└── 005_add_embeddings_table.sql
```

Ask Claude to:
- Generate numbered migration files
- Include both `up` and `down` migrations
- Add appropriate indexes (including vector indexes)
- Document migration purpose

---

## Environment-Specific Configuration

### Development (.env.development)
```env
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/myapp_dev
POSTGRES_DB=myapp_dev
```

### Testing (.env.test)
```env
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/myapp_test
POSTGRES_DB=myapp_test
```

### Production (.env.production)
```env
DATABASE_URL=postgresql://user:password@prod-host:5432/myapp_prod
# Use strong passwords
# Enable SSL: ?sslmode=require
# Use connection pooling
DATABASE_POOL_MIN=5
DATABASE_POOL_MAX=20
```

---

## ORM Integration Examples

### Prisma (Recommended for TypeScript)
```bash
# Install Prisma
npm install prisma @prisma/client

# Initialize Prisma
npx prisma init

# Ask Claude to create your schema
# "Based on my project-spec.md, create a Prisma schema"

# For pgvector support, add to schema.prisma:
# unsupportedTypes = ["vector"]

# Generate Prisma client
npx prisma generate

# Run migrations
npx prisma migrate dev
```

### Drizzle ORM
```bash
npm install drizzle-orm postgres
npm install -D drizzle-kit

# Ask Claude:
# "Create Drizzle schema files for my database"
# "Add pgvector column types to my Drizzle schema"
```

### Raw SQL with node-postgres
```bash
npm install pg

# For pgvector:
npm install pgvector

# Claude can help with:
# "Write a database connection pool setup using node-postgres"
# "Create functions to insert and query pgvector embeddings"
```

---

## MCP Server Configuration

### Project-Scoped (Team Shared)
```bash
# Store in .mcp.json (committed to git, no secrets!)
claude mcp add --transport stdio db --scope project -- npx -y @bytebase/dbhub \
  --dsn "postgresql://readonly:pass@localhost:5432/myapp"
```

### User-Scoped (Personal)
```bash
# Store in user config (private, can include credentials)
claude mcp add --transport stdio db --scope user -- npx -y @bytebase/dbhub \
  --dsn "postgresql://postgres:postgres@localhost:5432/myapp"
```

### Multiple Environments
```bash
# Development database
claude mcp add --transport stdio db-dev -- npx -y @bytebase/dbhub \
  --dsn "postgresql://postgres:postgres@localhost:5432/myapp_dev"

# Production database (read-only recommended!)
claude mcp add --transport stdio db-prod -- npx -y @bytebase/dbhub \
  --dsn "postgresql://readonly_user:pass@prod.db.com:5432/myapp"
```

---

## Troubleshooting

### Connection Issues

**Problem**: Can't connect to PostgreSQL
```bash
# Check if container is running
docker-compose ps

# Check logs for errors
docker-compose logs postgres

# Verify port is not in use
lsof -i :5432

# Restart PostgreSQL
docker-compose restart postgres
```

**Problem**: "password authentication failed"
- Check credentials in `.env` file
- Ensure `DATABASE_URL` matches `POSTGRES_USER` and `POSTGRES_PASSWORD`
- Try: `docker-compose down -v && docker-compose up -d` (WARNING: deletes data)

### pgvector Issues

**Problem**: "extension vector does not exist"
```sql
-- Enable the extension
CREATE EXTENSION IF NOT EXISTS vector;
```

**Problem**: Wrong vector dimensions
- OpenAI ada-002: 1536 dimensions
- OpenAI text-embedding-3-small: 1536 dimensions
- OpenAI text-embedding-3-large: 3072 dimensions
- Ensure your vector column matches: `vector(1536)` or `vector(3072)`

### Performance Issues

Ask Claude:
```
"Analyze my database schema for performance bottlenecks"
"What indexes should I add to improve query performance?"
"Review this slow query and suggest optimizations"
"How can I optimize my pgvector similarity search queries?"
```

### Data Loss Prevention

**Always**:
- Backup before major changes
- Test migrations in development first
- Use version control for migration files
- Document schema changes in `changelog.md`

**Never**:
- Run `docker-compose down -v` in production
- Delete migration files after they're applied
- Commit `.env` files with real credentials
- Skip backups before schema changes

---

## Integration with Claude Code Workflow

### Phase 1: Planning
```
"Based on my project-spec.md, design a PostgreSQL schema that supports:
- User authentication
- Multi-tenancy
- Audit logging
- Vector embeddings for semantic search (if needed)"
```

### Phase 2: Setup
1. Start Docker Compose (with pgvector if needed)
2. Install PostgreSQL MCP
3. Ask Claude to generate initial schema
4. Review and apply migrations

### Phase 3: Build
```
"Create a migration to add a 'comments' table"
"Generate a query to fetch user posts with comment counts"
"Add full-text search to the posts table"
"Set up pgvector for document similarity search"
```

---

## Resources

### PostgreSQL Documentation
- Official Docs: https://www.postgresql.org/docs/
- Docker Hub: https://hub.docker.com/_/postgres
- Best Practices: https://www.postgresql.org/docs/current/tutorial.html

### pgvector Resources
- GitHub: https://github.com/pgvector/pgvector
- Docker Image: https://hub.docker.com/r/pgvector/pgvector
- Documentation: https://github.com/pgvector/pgvector#getting-started
- Tutorials: https://github.com/pgvector/pgvector#examples

### Claude Code Integration
- MCP Servers: https://github.com/modelcontextprotocol/servers
- DBHub MCP: `@bytebase/dbhub`

### Tools
- pgAdmin: https://www.pgadmin.org/
- DBeaver: https://dbeaver.io/
- Prisma: https://www.prisma.io/
- Drizzle: https://orm.drizzle.team/

---

## Next Steps

1. ✅ Start PostgreSQL: `docker-compose up -d`
2. ✅ Install MCP server (see commands above)
3. ✅ Enable pgvector if needed for AI features
4. ✅ Ask Claude to design your schema
5. ✅ Generate and apply migrations
6. ✅ Update `architecture.md` with database design
7. ✅ Document schema in `docs/` folder

**Pro Tip**: Keep `project-status.md` updated with database changes and migration history!
