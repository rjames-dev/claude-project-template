# PostgreSQL MCP Enhancement Plan for claude-memory

**Date**: 2024-12-24
**Context**: Integration plan for adding PostgreSQL MCP (`@bytebase/dbhub`) to claude-memory system
**Machine**: M4 Air (development)
**Reference**: This document is part of claude-project-template

---

## Executive Summary

The claude-memory system currently uses a **custom MCP server** with 3 high-level tools (search_memory, get_timeline, get_snapshot). Adding the **PostgreSQL MCP** would provide **direct database access** for:

- Advanced analytics and insights
- Schema evolution and migrations
- Data quality monitoring
- Embedding optimization
- Custom query building
- Database maintenance

This creates a **two-tier MCP architecture**: custom MCP for user-facing operations + PostgreSQL MCP for power-user database operations.

---

## Current State Analysis

### claude-memory Architecture (Phase 6C)

**Components:**
- PostgreSQL 15 + pgvector (embeddings)
- Custom Node.js MCP server (search, timeline, snapshot tools)
- Auto-capture hooks (PreCompact/PostCompact)
- Two-tier AI summaries (Ollama → Claude Sonnet enhancement)
- Session-aware summarization with metadata extraction

**Database Schema:**
```sql
-- context_snapshots table
- id (Primary Key)
- project_path, session_id
- timestamp, context_window_size
- trigger_event
- raw_context (JSONB)
- summary, tags[], mentioned_files[]
- key_decisions[], bugs_fixed[]
- embedding (vector(384))
- git_commit_hash, git_branch
- created_by, storage_size_bytes
- transcript_path

-- Indexes:
- idx_project_path
- idx_session_id
- idx_timestamp_desc
- idx_trigger_event
```

**Database Connection:**
```
Host: localhost:5435
Database: claude_memory
User: memory_admin
Password: (in .env)
```

---

## Enhancement Opportunities

### 1. Schema Evolution & Migrations

**Current Gap:** No automated way to evolve database schema as system grows.

**With PostgreSQL MCP:**
```
"Add a summary_quality_score column (1-10) to track AI summary quality"
"Create index on (project_path, timestamp DESC) for faster timeline queries"
"Add table for tracking cross-snapshot relationships"
"Generate migration to add model_version field (track which AI model generated summary)"
```

**Implementation:**
- Ask Claude to design migrations
- Review and approve
- Execute via MCP or save as SQL files
- Track in migration history

---

### 2. Data Quality & Health Monitoring

**Current Gap:** No automated checks for missing embeddings, poor summaries, or data inconsistencies.

**With PostgreSQL MCP:**
```sql
-- Find snapshots missing embeddings
SELECT id, project_path, timestamp
FROM context_snapshots
WHERE embedding IS NULL;

-- Find unusually short summaries (potential quality issues)
SELECT id, length(summary) as summary_length, project_path
FROM context_snapshots
WHERE length(summary) < 200
ORDER BY summary_length;

-- Check for duplicate snapshots
SELECT project_path, session_id, COUNT(*)
FROM context_snapshots
GROUP BY project_path, session_id
HAVING COUNT(*) > 1;

-- Find snapshots that would benefit from enhancement
SELECT id, project_path, trigger_event, length(summary)
FROM context_snapshots
WHERE length(summary) < 500
  AND created_at > NOW() - INTERVAL '30 days'
  AND trigger_event LIKE '%important%';
```

**Slash Command Ideas:**
```bash
/mem-health-check      # Run data quality queries
/mem-find-candidates   # Find snapshots to enhance
/mem-db-stats         # Show database statistics
```

---

### 3. Advanced Analytics

**Current Gap:** Limited insight into development patterns across projects.

**With PostgreSQL MCP:**
```sql
-- Project activity heatmap
SELECT
  project_path,
  DATE_TRUNC('week', timestamp) as week,
  COUNT(*) as session_count
FROM context_snapshots
GROUP BY project_path, week
ORDER BY week DESC;

-- Most common tag combinations
SELECT
  unnest(tags) as tag,
  COUNT(*) as frequency
FROM context_snapshots
GROUP BY tag
ORDER BY frequency DESC;

-- Average context window size by project
SELECT
  project_path,
  AVG(context_window_size) as avg_window,
  MAX(context_window_size) as max_window
FROM context_snapshots
GROUP BY project_path;

-- Git branch analysis
SELECT
  git_branch,
  COUNT(*) as commits,
  AVG(storage_size_bytes) as avg_size
FROM context_snapshots
WHERE git_branch IS NOT NULL
GROUP BY git_branch;
```

---

### 4. Vector Embedding Optimization

**Current Gap:** No visibility into embedding quality or distribution.

**With PostgreSQL MCP:**
```sql
-- Check embedding dimensions and completeness
SELECT
  COUNT(*) as total,
  COUNT(embedding) as with_embedding,
  COUNT(*) - COUNT(embedding) as missing_embedding
FROM context_snapshots;

-- Find potential embedding duplicates (cosine similarity near 1.0)
SELECT
  a.id as id1,
  b.id as id2,
  1 - (a.embedding <=> b.embedding) as similarity
FROM context_snapshots a
CROSS JOIN context_snapshots b
WHERE a.id < b.id
  AND 1 - (a.embedding <=> b.embedding) > 0.95
ORDER BY similarity DESC
LIMIT 20;

-- Embedding clustering analysis
-- Find snapshots with no close neighbors (outliers)
SELECT
  s.id,
  s.project_path,
  s.summary,
  (
    SELECT MIN(1 - (s.embedding <=> other.embedding))
    FROM context_snapshots other
    WHERE other.id != s.id
  ) as closest_similarity
FROM context_snapshots s
WHERE (
  SELECT MIN(1 - (s.embedding <=> other.embedding))
  FROM context_snapshots other
  WHERE other.id != s.id
) < 0.3;  -- Very different from everything else
```

---

### 5. Cross-Project Pattern Recognition

**Current Gap:** No way to find similar work patterns across different projects.

**With PostgreSQL MCP:**
```sql
-- Find all Docker-related work across projects
SELECT
  project_path,
  COUNT(*) as docker_sessions,
  array_agg(DISTINCT unnest(tags)) as all_tags
FROM context_snapshots
WHERE 'docker' = ANY(tags)
GROUP BY project_path;

-- Find authentication implementations across projects
SELECT
  project_path,
  summary,
  tags
FROM context_snapshots
WHERE
  'security' = ANY(tags)
  OR summary ILIKE '%authentication%'
  OR summary ILIKE '%auth%'
ORDER BY timestamp DESC;

-- Compare testing practices across projects
SELECT
  project_path,
  COUNT(*) FILTER (WHERE 'testing' = ANY(tags)) as test_sessions,
  COUNT(*) as total_sessions,
  ROUND(
    100.0 * COUNT(*) FILTER (WHERE 'testing' = ANY(tags)) / COUNT(*),
    2
  ) as test_percentage
FROM context_snapshots
GROUP BY project_path
ORDER BY test_percentage DESC;
```

---

### 6. Database Maintenance & Operations

**With PostgreSQL MCP:**
```sql
-- Analyze table size and growth
SELECT
  pg_size_pretty(pg_total_relation_size('context_snapshots')) as total_size,
  pg_size_pretty(pg_relation_size('context_snapshots')) as table_size,
  pg_size_pretty(pg_total_relation_size('context_snapshots') - pg_relation_size('context_snapshots')) as index_size;

-- Index usage statistics
SELECT
  schemaname,
  tablename,
  indexname,
  idx_scan,
  idx_tup_read,
  idx_tup_fetch
FROM pg_stat_user_indexes
WHERE tablename = 'context_snapshots'
ORDER BY idx_scan DESC;

-- Vacuum and analyze recommendations
SELECT
  relname,
  n_dead_tup,
  n_live_tup,
  ROUND(100.0 * n_dead_tup / NULLIF(n_live_tup + n_dead_tup, 0), 2) as dead_pct
FROM pg_stat_user_tables
WHERE relname = 'context_snapshots';
```

---

## Implementation Plan

### Phase 1: Setup & Testing (M4 Air)

**Tasks:**
1. ✅ Install PostgreSQL MCP on M4 Air
   ```bash
   claude mcp add --transport stdio db --scope user -- npx -y @bytebase/dbhub \
     --dsn "postgresql://memory_admin:PASSWORD@localhost:5435/claude_memory"
   ```

2. ✅ Verify connection and basic queries
   ```
   "Show me the schema of context_snapshots"
   "Count total snapshots"
   "Show me the most recent 5 snapshots"
   ```

3. ✅ Test vector operations
   ```
   "Check if pgvector extension is enabled"
   "Show me a sample embedding from the database"
   ```

**Success Criteria:**
- MCP connects successfully
- Can query schema and data
- Vector operations work

---

### Phase 2: Documentation Integration

**Tasks:**
1. Update `claude-memory/README.md`:
   ```markdown
   ## PostgreSQL MCP Integration

   For advanced database operations, you can install the PostgreSQL MCP:

   See [claude-project-template/postgres-setup.md](../claude-project-template/postgres-setup.md)
   for general PostgreSQL MCP setup guide.

   ### claude-memory Specific Setup

   [connection string for claude_memory database]
   [common queries specific to memory system]
   ```

2. Create `claude-memory/docs/postgresql-mcp-queries.md`:
   - Data quality checks
   - Analytics queries
   - Maintenance operations
   - Vector optimization queries

3. Reference template in setup docs:
   ```markdown
   📖 **General PostgreSQL Best Practices**:
   See `../claude-project-template/postgres-setup.md`

   📖 **Memory System Specific**:
   See `docs/postgresql-mcp-queries.md`
   ```

---

### Phase 3: Slash Commands (Optional)

Create new slash commands that leverage PostgreSQL MCP:

**`.claude/commands/mem-db-health.md`**
```markdown
# Database Health Check

Run comprehensive health checks on the memory database:
- Check for missing embeddings
- Find unusually short summaries
- Identify potential duplicates
- Verify index efficiency
- Show database size statistics
```

**`.claude/commands/mem-analytics.md`**
```markdown
# Memory Analytics

Generate insights from your development history:
- Project activity over time
- Most common tags
- Tag combinations
- Cross-project patterns
```

**`.claude/commands/mem-optimize.md`**
```markdown
# Database Optimization

Analyze and suggest optimizations:
- Index usage statistics
- Query performance analysis
- Embedding quality metrics
- Vacuum and analyze recommendations
```

---

### Phase 4: Schema Evolution Support

**Goals:**
- Make it easy to evolve schema as needs change
- Track migrations properly
- Test changes safely

**Approach:**
1. Create `claude-memory/migrations/` directory
2. Use PostgreSQL MCP to generate migration files
3. Document migration workflow in README
4. Add rollback procedures

**Example Workflow:**
```
User: "I want to add a confidence_score column to track summary quality"

Claude (via PostgreSQL MCP):
1. Shows current schema
2. Generates migration SQL
3. Suggests index on new column if needed
4. Creates rollback migration
5. Saves to migrations/YYYYMMDD_add_confidence_score.sql
```

---

## Architecture: Two-Tier MCP System

### High-Level MCP (Current - `memory`)
**Purpose:** User-facing semantic operations
**Tools:**
- `search_memory` - Semantic search with embeddings
- `get_timeline` - Chronological project history
- `get_snapshot` - Retrieve specific snapshot details

**Use Cases:**
- "Find when I worked on authentication"
- "Show me my Docker work from last month"
- "Get details on snapshot #42"

### Low-Level MCP (New - `db`)
**Purpose:** Power-user database operations
**Tools:** Direct SQL access via @bytebase/dbhub

**Use Cases:**
- "Add a new column for tracking enhancement status"
- "Find all snapshots with missing embeddings"
- "Analyze the distribution of my project tags"
- "Optimize the vector index parameters"

### When to Use Each:

| Task | Use MCP | Reason |
|------|---------|--------|
| Search past work | `memory` | Semantic search optimized for finding relevant context |
| View project timeline | `memory` | Formatted, user-friendly output |
| Add database column | `db` | Direct schema modification |
| Analyze tag patterns | `db` | Complex aggregation queries |
| Find data quality issues | `db` | SQL is more expressive for this |
| Get snapshot by ID | `memory` | Handles formatting and context nicely |

---

## Reference Implementation

### claude-project-template Integration

The `claude-project-template` repository now includes:

1. **`postgres-setup.md`** - Comprehensive PostgreSQL + MCP guide
   - Docker setup with pgvector
   - MCP installation
   - Common operations
   - Best practices

2. **`docker-compose.yml`** - PostgreSQL template
   - Standard PostgreSQL image
   - pgvector option documented
   - Environment-based configuration

3. **`.env.example`** - PostgreSQL variables
   - Connection strings
   - Docker configuration
   - Best practices for secrets

### Adaptation for claude-memory

Instead of duplicating, **reference** the template:

**In claude-memory README:**
```markdown
## PostgreSQL MCP Setup

claude-memory uses PostgreSQL with pgvector for embeddings and semantic search.

### General Setup
For general PostgreSQL + Docker + MCP setup, see:
📖 [claude-project-template/postgres-setup.md](../claude-project-template/postgres-setup.md)

### claude-memory Specific Configuration

Connection string for claude_memory database:
\`\`\`bash
claude mcp add --transport stdio db --scope user -- npx -y @bytebase/dbhub \
  --dsn "postgresql://memory_admin:${CONTEXT_DB_PASSWORD}@localhost:5435/claude_memory"
\`\`\`

For memory-specific queries and analytics, see:
📖 [docs/postgresql-mcp-queries.md](./docs/postgresql-mcp-queries.md)
```

---

## Testing Checklist

Before deploying to production (M2 MAX or other machines):

### Connection Tests
- [ ] MCP connects to database
- [ ] Can query schema
- [ ] Can query data
- [ ] Vector operations work

### Query Tests
- [ ] Data quality queries run successfully
- [ ] Analytics queries return expected results
- [ ] Schema modification works (in test DB)
- [ ] Backup/restore procedures validated

### Integration Tests
- [ ] Works alongside existing `memory` MCP
- [ ] No port conflicts
- [ ] No performance degradation
- [ ] Documentation is clear and accurate

---

## Rollout Strategy

### Development (M4 Air)
1. Install and configure PostgreSQL MCP
2. Test all queries and operations
3. Create documentation and examples
4. Build slash commands

### Testing (M2 MAX)
1. Deploy same configuration
2. Run test suite
3. Validate performance
4. Stress test with real data

### Production (Other Machines)
1. Document setup process
2. Create automated setup script
3. Include in claude-memory installation guide

---

## Expected Benefits

### Immediate:
- ✅ Direct database access for troubleshooting
- ✅ Ad-hoc queries for insights
- ✅ Schema inspection and documentation

### Short-term:
- ✅ Data quality monitoring
- ✅ Analytics and reporting
- ✅ Better understanding of embedding quality

### Long-term:
- ✅ Schema evolution capability
- ✅ Cross-project pattern recognition
- ✅ Advanced optimization
- ✅ Automated maintenance

---

## Potential Challenges

### 1. Complexity
**Issue:** Two MCP servers to maintain
**Mitigation:** Clear documentation on when to use each

### 2. Security
**Issue:** Direct database access could be dangerous
**Mitigation:** Use read-only user for queries, require approval for schema changes

### 3. Performance
**Issue:** Complex queries could slow down system
**Mitigation:** Test queries on copy of database first, add EXPLAIN ANALYZE

### 4. Learning Curve
**Issue:** Users need to understand SQL
**Mitigation:** Provide common query examples, create slash commands for frequent operations

---

## Next Actions

1. **On M4 Air:**
   - [ ] Install PostgreSQL MCP
   - [ ] Test basic connectivity
   - [ ] Run sample queries from this document
   - [ ] Document any issues or observations

2. **Documentation:**
   - [ ] Create `docs/postgresql-mcp-queries.md` in claude-memory
   - [ ] Update claude-memory README with MCP setup
   - [ ] Add reference to claude-project-template

3. **Enhancement:**
   - [ ] Create slash commands for common operations
   - [ ] Build query library for analytics
   - [ ] Add health check automation

4. **Testing:**
   - [ ] Validate on M2 MAX
   - [ ] Performance benchmarks
   - [ ] Integration tests

---

## Conclusion

Adding PostgreSQL MCP to claude-memory creates a **powerful two-tier architecture**:
- **High-level MCP** for user-facing semantic operations
- **Low-level MCP** for power-user database operations

By **referencing claude-project-template** as the canonical source for PostgreSQL best practices, we:
- Avoid documentation duplication
- Maintain consistency across projects
- Create a reusable pattern for future projects

The integration enhances claude-memory with:
- Advanced analytics
- Data quality monitoring
- Schema evolution capability
- Better insights into development patterns

---

**Document Status:** Ready for M4 Air implementation
**Created:** 2024-12-24
**Last Updated:** 2024-12-24
**Next Review:** After M4 Air testing
