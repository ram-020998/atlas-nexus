# Phase 1a — Project Setup & Data Layer

> **Phase**: 1a of 4b
> **Prerequisites**: None (this is the first phase)
> **Estimated Duration**: 3-4 days
> **Goal**: Monorepo initialized, PostgreSQL running, Prisma schema deployed, authentication working for both humans and agents.

---

## Status: ⬜ Not Started

**Tasks Completed**: 0 / 18

---

## Tasks

### 1. Initialize Monorepo

- [ ] **1.1** Create `package.json` at repo root with `"private": true` and workspace config
- [ ] **1.2** Create `pnpm-workspace.yaml` defining workspaces: `apps/*`, `packages/*`
- [ ] **1.3** Create `.gitignore` (node_modules, dist, .env, .next, postgres data)
- [ ] **1.4** Create `.nvmrc` with Node.js version `20`
- [ ] **1.5** Run `pnpm init` and verify workspace resolution works

**Acceptance Criteria**:
- `pnpm install` runs without errors from repo root
- Workspace packages are linked correctly

**Files Created**:
- `package.json`
- `pnpm-workspace.yaml`
- `.gitignore`
- `.nvmrc`

---

### 2. Shared Types Package

- [ ] **2.1** Create `packages/shared/package.json` with name `@atlas-nexus/shared`
- [ ] **2.2** Create `packages/shared/tsconfig.json`
- [ ] **2.3** Create `packages/shared/src/index.ts` (barrel export)
- [ ] **2.4** Create `packages/shared/src/types/enums.ts` with all enums:
  - `DocumentType`: `doc`, `sheet`, `slides`
  - `DocumentStatus`: `draft`, `in_review`, `approved`, `archived`
  - `ContentType`: `richtext`, `table`, `diagram`, `code`, `slide`
  - `FeatureStatus`: `active`, `completed`, `archived`
  - `LinkType`: `jira`, `github`, `figma`, `confluence`, `other`

**Acceptance Criteria**:
- Enums are importable from `@atlas-nexus/shared` in both `apps/api` and `apps/web`

**Files Created**:
- `packages/shared/package.json`
- `packages/shared/tsconfig.json`
- `packages/shared/src/index.ts`
- `packages/shared/src/types/enums.ts`

**Reference**: `requirements/03-system-architecture.md` § Project Structure

---

### 3. Docker Compose — PostgreSQL

- [ ] **3.1** Create `docker-compose.yml` with PostgreSQL 16 Alpine service
  - Port: `5432:5432`
  - Database: `atlas_nexus`
  - User: `atlas_nexus`
  - Password: from environment variable
  - Volume: `pgdata` for persistence
- [ ] **3.2** Create `.env.example` with all required environment variables
- [ ] **3.3** Create `.env` (gitignored) with local development values
- [ ] **3.4** Verify PostgreSQL starts: `docker compose up -d postgres` and connect via `psql`

**Acceptance Criteria**:
- `docker compose up -d` starts PostgreSQL
- Can connect to database from host machine
- Data persists across container restarts

**Files Created**:
- `docker-compose.yml`
- `.env.example`
- `.env`

**Reference**: `requirements/03-system-architecture.md` § Deployment Architecture

---

### 4. NestJS Backend Setup

- [ ] **4.1** Initialize NestJS app in `apps/api/` using `@nestjs/cli`
  - Install dependencies: `@nestjs/graphql`, `@nestjs/apollo`, `@apollo/server`, `graphql`
  - Install Prisma: `prisma`, `@prisma/client`
  - Install auth: `@nestjs/passport`, `@nestjs/jwt`, `passport-jwt`, `bcrypt`
  - Install validation: `class-validator`, `class-transformer`
- [ ] **4.2** Configure `app.module.ts` with GraphQL module (code-first approach)
  - Set `autoSchemaFile: true`
  - Set `playground: true`
  - Set `sortSchema: true`
- [ ] **4.3** Configure CORS for `http://localhost:3000`
- [ ] **4.4** Create `apps/api/tsconfig.json` extending root config, with path aliases for `@atlas-nexus/shared`
- [ ] **4.5** Verify NestJS starts: `pnpm --filter api dev` → GraphQL Playground accessible at `http://localhost:4000/graphql`

**Acceptance Criteria**:
- NestJS starts without errors
- GraphQL Playground loads in browser
- A test query `{ __typename }` returns a response

**Files Created**:
- `apps/api/package.json`
- `apps/api/tsconfig.json`
- `apps/api/src/main.ts`
- `apps/api/src/app.module.ts`

**Reference**: `requirements/03-system-architecture.md` § Technology Stack

---

### 5. Prisma Schema & Migrations

- [ ] **5.1** Create `apps/api/prisma/schema.prisma` with the complete data model:
  - `Organization`, `Team`, `TeamMember`, `Feature`, `Folder`
  - `Document`, `Content`, `ContentVersion`
  - `Comment`, `DocumentLock`, `ExternalLink`
  - `Template`, `TemplateTag`
  - `User`
  - All relations, indexes, and constraints as defined in requirements
- [ ] **5.2** Create Prisma module: `apps/api/src/prisma/prisma.module.ts` and `prisma.service.ts`
  - PrismaService extends PrismaClient
  - Implements `OnModuleInit` (connect on startup)
  - Global module (available to all other modules)
- [ ] **5.3** Run `npx prisma migrate dev --name init` to create initial migration
- [ ] **5.4** Verify all tables exist: connect to PostgreSQL and list tables

**Acceptance Criteria**:
- All 14 tables created in PostgreSQL
- All foreign keys and indexes in place
- PrismaService connects successfully on NestJS startup
- `npx prisma studio` shows all models

**Files Created**:
- `apps/api/prisma/schema.prisma`
- `apps/api/prisma/migrations/` (auto-generated)
- `apps/api/src/prisma/prisma.module.ts`
- `apps/api/src/prisma/prisma.service.ts`

**Reference**: `requirements/04-data-model.md` § Complete Prisma Schema

---

### 6. Authentication — JWT & API Key

- [ ] **6.1** Create auth module: `apps/api/src/modules/auth/auth.module.ts`
- [ ] **6.2** Create auth service: `auth.service.ts`
  - `validateUser(email, password)` — bcrypt compare
  - `login(user)` — generate JWT with `{ sub: userId, orgId, email }`
  - `validateApiKey(key)` — lookup agent user by API key
- [ ] **6.3** Create JWT strategy: `strategies/jwt.strategy.ts`
  - Extract token from Authorization Bearer header
  - Validate and decode payload
  - Attach user to request
- [ ] **6.4** Create auth guard: `apps/api/src/common/guards/auth.guard.ts`
  - Check `X-API-Key` header first → validate against agent user
  - Fall back to `Authorization: Bearer` → validate JWT
  - Reject if neither present
  - Attach authenticated user to GraphQL context
- [ ] **6.5** Create login REST endpoint: `POST /auth/login`
  - Input: `{ email, password }`
  - Output: `{ accessToken, user: { id, name, email } }`
  - Return 401 on invalid credentials
- [ ] **6.6** Apply auth guard globally to all GraphQL resolvers
- [ ] **6.7** Create `@CurrentUser()` decorator to extract user from GraphQL context

**Acceptance Criteria**:
- `POST /auth/login` with valid credentials returns JWT
- `POST /auth/login` with invalid credentials returns 401
- GraphQL queries with valid JWT succeed
- GraphQL queries with valid API key succeed
- GraphQL queries without auth return 401
- `@CurrentUser()` decorator returns the authenticated user in resolvers

**Files Created**:
- `apps/api/src/modules/auth/auth.module.ts`
- `apps/api/src/modules/auth/auth.service.ts`
- `apps/api/src/modules/auth/auth.resolver.ts`
- `apps/api/src/modules/auth/strategies/jwt.strategy.ts`
- `apps/api/src/modules/auth/dto/login.input.ts`
- `apps/api/src/common/guards/auth.guard.ts`
- `apps/api/src/common/decorators/current-user.decorator.ts`

**Reference**: `requirements/11-authentication.md` § Auth Guard Implementation

---

### 7. Seed Script

- [ ] **7.1** Create `apps/api/prisma/seed.ts`:
  - Create default Organization: "Atlas Nexus"
  - Create admin user: `admin@atlas-nexus.local` with bcrypt-hashed password
  - Create agent user: "Kiro" with `isAgent: true` and generated API key
  - Print API key to console (shown only once)
- [ ] **7.2** Add seed command to `apps/api/package.json`: `"prisma": { "seed": "ts-node prisma/seed.ts" }`
- [ ] **7.3** Run seed and verify: admin can login, agent API key works

**Acceptance Criteria**:
- `npx prisma db seed` creates org, admin user, and Kiro agent user
- Admin can login via `POST /auth/login`
- Agent can query GraphQL with the printed API key
- Running seed twice doesn't create duplicates (upsert logic)

**Files Created**:
- `apps/api/prisma/seed.ts`

**Reference**: `requirements/11-authentication.md` § Seed Script

---

## Phase 1a Completion Checklist

When all tasks above are `[x]`, verify:

- [ ] `docker compose up -d` starts PostgreSQL
- [ ] `pnpm --filter api dev` starts NestJS with GraphQL Playground
- [ ] All 14 database tables exist
- [ ] `POST /auth/login` returns JWT for admin user
- [ ] GraphQL query with JWT header succeeds
- [ ] GraphQL query with `X-API-Key` header succeeds
- [ ] GraphQL query without auth returns 401
- [ ] Shared types package is importable in the API app

**When complete**: Update `00-index.md` → Phase 1a status to ✅, then proceed to Phase 1b.
