# Phase 4b — Documentation & Deployment

> **Phase**: 4b of 4b (FINAL PHASE)
> **Prerequisites**: Phase 4a complete (UI polish done)
> **Estimated Duration**: 2-3 days
> **Goal**: Comprehensive documentation for developers, agents, and users. Docker Compose production configuration. README with setup instructions. System is ready for team-wide use.

---

## Status: ⬜ Not Started

**Tasks Completed**: 0 / 14

---

## Tasks

### 1. Agent Integration Guide

- [ ] **1.1** Create `docs/agent-integration-guide.md`:
  - **Overview**: What Atlas Nexus is and how agents interact with it
  - **Authentication**: How to use the API key (`X-API-Key` header)
  - **Core Workflow**:
    1. Discover templates: `templates(orgId, name?, type?, tags?)`
    2. Navigate hierarchy: `teams → features → folders`
    3. Create documents: `createDocument(input)` with template and sections
    4. Read documents: `document(id)` or `content(documentId, sectionKey)`
    5. Update content: `updateContent(documentId, sectionKey, input)`
    6. Search: `search(input)`
    7. Add comments: `createComment(input)`
  - **Complete query/mutation examples** for each operation (copy-pasteable)
  - **Error handling**: Common errors and how to handle them
  - **Rate limits**: 300 requests/minute for agents
  - **Best practices**:
    - Use section-level reads instead of full document reads
    - Use metadata filters to narrow queries
    - Check `updatedAt` before re-reading unchanged documents
    - Use the feature context query for full feature overview

**Acceptance Criteria**:
- A developer can configure an agent to use Atlas Nexus by following this guide alone
- All GraphQL examples are correct and tested
- Error codes and handling are documented

**Files Created**:
- `docs/agent-integration-guide.md`

**Reference**: `requirements/05-api-design.md` § Agent-Specific API Patterns

---

### 2. Template Authoring Guide

- [ ] **2.1** Create `docs/template-authoring-guide.md`:
  - **What templates are** and why they matter
  - **Template types**: doc, sheet, slides
  - **Doc template schema**: How to define sections with content types
  - **Sheet template schema**: How to define columns with types and options
  - **Slides template schema**: How to define slide layouts
  - **Content types explained**: richtext, table, diagram, code, slide
  - **Tags and scoping**: Org-level vs team-level, tagging best practices
  - **Examples**: Complete template JSON for each type
  - **Creating via API**: GraphQL mutation example
  - **Creating via UI**: Step-by-step with screenshots (placeholder for screenshots)

**Acceptance Criteria**:
- A user or agent can create a custom template by following this guide
- All schema examples are valid and match the system's expectations
- Content type data structures are fully documented

**Files Created**:
- `docs/template-authoring-guide.md`

**Reference**: `requirements/06-template-system.md`

---

### 3. User Guide

- [ ] **3.1** Create `docs/user-guide.md`:
  - **Getting started**: Login, navigate the dashboard
  - **Browsing**: Teams, features, folders, documents
  - **Viewing documents**: Doc view, sheet view, slides view
  - **Editing documents**: Entering edit mode, locking, saving, exiting
  - **Creating documents**: From template, blank document
  - **Comments**: Adding, replying, resolving
  - **Version history**: Viewing versions, restoring
  - **External links**: Adding Jira/GitHub/Figma links
  - **Search**: Global search, filters, keyboard shortcut
  - **Keyboard shortcuts**: Full list
  - **Templates**: Browsing, creating

**Acceptance Criteria**:
- A new team member can use Atlas Nexus by following this guide
- All features are documented with clear instructions

**Files Created**:
- `docs/user-guide.md`

---

### 4. API Documentation

- [ ] **4.1** Verify GraphQL Playground is accessible and shows full schema
- [ ] **4.2** Add descriptions to all GraphQL types, queries, and mutations using NestJS `@nestjs/graphql` decorators:
  - Every type has a `description` in `@ObjectType({ description: '...' })`
  - Every field has a `description` in `@Field({ description: '...' })`
  - Every query/mutation has a `description` in `@Query({ description: '...' })`
- [ ] **4.3** Create `docs/api-reference.md`:
  - Link to GraphQL Playground
  - Authentication instructions (JWT and API key)
  - List of all queries with brief descriptions
  - List of all mutations with brief descriptions
  - Error codes reference table

**Acceptance Criteria**:
- GraphQL Playground shows descriptions for all types and operations
- API reference document provides a quick overview of all endpoints
- Error codes are documented with descriptions and examples

**Files Created/Modified**:
- `docs/api-reference.md` (new)
- All resolver and model files (modified — add descriptions)

---

### 5. Docker Compose Production Configuration

- [ ] **5.1** Update `docker-compose.yml` to include all three services:
  ```yaml
  services:
    postgres:  # PostgreSQL 16
    api:       # NestJS backend (port 4000)
    web:       # Next.js frontend (port 3000)
  ```
- [ ] **5.2** Create `apps/api/Dockerfile`:
  - Multi-stage build: install deps → build → production image
  - Use `node:20-alpine` as base
  - Run Prisma generate in build stage
  - Copy built output to production stage
  - Expose port 4000
- [ ] **5.3** Create `apps/web/Dockerfile`:
  - Multi-stage build: install deps → build → production image
  - Use `node:20-alpine` as base
  - Build Next.js in standalone mode
  - Expose port 3000
- [ ] **5.4** Verify full stack starts with `docker compose up`:
  - PostgreSQL starts and is healthy
  - API starts, runs migrations, connects to DB
  - Web starts and connects to API
  - Login works end-to-end
- [ ] **5.5** Add startup script that runs migrations and seed on first boot:
  - Check if database is empty → run seed
  - Always run pending migrations

**Acceptance Criteria**:
- `docker compose up` starts the entire stack from scratch
- First boot creates database, runs migrations, seeds data
- All three services are healthy and communicating
- Login → browse → view document works end-to-end

**Files Created/Modified**:
- `docker-compose.yml` (modified — add api and web services)
- `apps/api/Dockerfile` (new)
- `apps/web/Dockerfile` (new)
- `scripts/startup.sh` (new — migration + seed script)

**Reference**: `requirements/03-system-architecture.md` § Deployment Architecture

---

### 6. Environment Variable Documentation

- [ ] **6.1** Update `.env.example` with all required variables:
  ```
  # Database
  DATABASE_URL=postgresql://atlas_nexus:password@localhost:5432/atlas_nexus

  # Auth
  JWT_SECRET=your-jwt-secret-here
  AGENT_API_KEY=your-agent-api-key-here

  # API
  API_PORT=4000
  CORS_ORIGIN=http://localhost:3000

  # Web
  NEXT_PUBLIC_API_URL=http://localhost:4000/graphql
  NEXT_PUBLIC_APP_NAME=Atlas Nexus
  ```
- [ ] **6.2** Document each variable in `docs/configuration.md`:
  - Variable name, description, required/optional, default value, example

**Acceptance Criteria**:
- `.env.example` contains all variables needed to run the system
- Configuration doc explains each variable

**Files Created/Modified**:
- `.env.example` (updated)
- `docs/configuration.md` (new)

---

### 7. Database Backup & Health

- [ ] **7.1** Create backup script: `scripts/backup.sh`
  - Uses `pg_dump` to create a timestamped backup
  - Compresses with gzip
  - Stores in `backups/` directory
- [ ] **7.2** Create restore script: `scripts/restore.sh`
  - Takes a backup file as argument
  - Restores to the database
- [ ] **7.3** Add health check endpoint: `GET /health`
  - Returns `{ status: "ok", database: "connected", uptime: "..." }`
  - Checks database connectivity
  - Returns 503 if database is unreachable
- [ ] **7.4** Add startup validation in NestJS `main.ts`:
  - Check all required environment variables are set
  - Check database connectivity
  - Log startup info: port, database status, environment

**Acceptance Criteria**:
- `./scripts/backup.sh` creates a compressed database backup
- `./scripts/restore.sh backup.sql.gz` restores from backup
- `GET /health` returns system status
- Missing environment variables cause a clear error on startup

**Files Created**:
- `scripts/backup.sh`
- `scripts/restore.sh`
- `apps/api/src/health/health.controller.ts` (or add to existing controller)

---

### 8. README

- [ ] **8.1** Create `README.md` at repo root:
  - **Project name and description**: Atlas Nexus — Agent-native document management platform
  - **Features list**: Key capabilities in bullet points
  - **Quick start**:
    1. Clone repo
    2. Copy `.env.example` to `.env`
    3. `docker compose up`
    4. Open `http://localhost:3000`
    5. Login with admin credentials
    6. Configure agent with API key
  - **Development setup**: pnpm install, run services individually
  - **Project structure**: Brief overview of monorepo layout
  - **Documentation links**: Agent guide, template guide, user guide, API reference
  - **Tech stack**: NestJS, Next.js, PostgreSQL, Prisma, GraphQL, TipTap, AG Grid, Reveal.js
  - **License**: (as appropriate)

**Acceptance Criteria**:
- A new developer can set up and run Atlas Nexus by following the README alone
- All documentation is linked
- Quick start works from a fresh clone

**Files Created**:
- `README.md`

---

## Phase 4b Completion Checklist

When all tasks above are `[x]`, verify:

- [ ] Agent integration guide is complete with tested examples
- [ ] Template authoring guide covers all template types
- [ ] User guide covers all features
- [ ] GraphQL Playground shows descriptions for all operations
- [ ] `docker compose up` starts the full stack from scratch
- [ ] First boot seeds the database automatically
- [ ] Health check endpoint works
- [ ] Backup and restore scripts work
- [ ] README quick start works from a fresh clone
- [ ] All environment variables are documented

**When complete**: Update `00-index.md` → Phase 4b status to ✅.

---

## 🎉 PROJECT COMPLETE

When Phase 4b is done, Atlas Nexus is ready for team-wide use:

- Agents can create, read, update, and search documents via GraphQL API
- Humans can view, edit, comment on, and manage documents in the web UI
- Templates enforce consistency across all document types
- Full-text search spans all content
- Version history tracks all changes
- The system runs locally with Docker Compose
- Documentation covers all use cases
