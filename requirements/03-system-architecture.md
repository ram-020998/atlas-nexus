# 03 — System Architecture

## 1. Architecture Overview

AgentDocs follows a standard three-tier web architecture with a clear separation between the API layer (consumed by agents and the frontend), the business logic layer, and the data layer. The system is designed to run on localhost for the first iteration, with a clear path to cloud deployment later.

```
┌─────────────────────────────────────────────────────────────────┐
│                        CLIENTS                                   │
│                                                                   │
│   ┌──────────────┐    ┌──────────────┐    ┌──────────────┐      │
│   │  Web Browser  │    │  Kiro Agent   │    │  Other Agents│      │
│   │  (Next.js)    │    │  (GraphQL)    │    │  (GraphQL)   │      │
│   └──────┬───────┘    └──────┬───────┘    └──────┬───────┘      │
│          │                    │                    │               │
└──────────┼────────────────────┼────────────────────┼──────────────┘
           │                    │                    │
           ▼                    ▼                    ▼
┌─────────────────────────────────────────────────────────────────┐
│                      API GATEWAY                                 │
│                                                                   │
│   ┌──────────────────────────────────────────────────────┐      │
│   │              NestJS Application                       │      │
│   │                                                       │      │
│   │   ┌─────────────┐  ┌─────────────┐  ┌────────────┐  │      │
│   │   │  GraphQL     │  │  REST        │  │  Auth      │  │      │
│   │   │  Resolver    │  │  (health,    │  │  Guard     │  │      │
│   │   │  Layer       │  │   uploads)   │  │            │  │      │
│   │   └──────┬──────┘  └──────┬──────┘  └─────┬──────┘  │      │
│   │          │                 │                │          │      │
│   │   ┌──────▼─────────────────▼────────────────▼──────┐  │      │
│   │   │              Service Layer                      │  │      │
│   │   │                                                 │  │      │
│   │   │  OrgService  TeamService  FeatureService       │  │      │
│   │   │  FolderService  DocumentService                │  │      │
│   │   │  TemplateService  ContentService               │  │      │
│   │   │  CommentService  SearchService                 │  │      │
│   │   │  VersionService  LockService                   │  │      │
│   │   │  UserService  AuthService                      │  │      │
│   │   └──────────────────┬──────────────────────────┘  │      │
│   │                      │                              │      │
│   │   ┌──────────────────▼──────────────────────────┐  │      │
│   │   │           Prisma ORM Layer                   │  │      │
│   │   └──────────────────┬──────────────────────────┘  │      │
│   └──────────────────────┼───────────────────────────┘  │      │
│                          │                               │      │
└──────────────────────────┼───────────────────────────────┘      │
                           │                                       │
┌──────────────────────────▼───────────────────────────────────────┐
│                      DATA LAYER                                   │
│                                                                   │
│   ┌──────────────────────────────────────────────────────┐      │
│   │                  PostgreSQL                           │      │
│   │                                                       │      │
│   │  ┌─────────┐ ┌──────────┐ ┌───────────┐ ┌────────┐  │      │
│   │  │  Orgs   │ │  Teams   │ │ Features  │ │Folders │  │      │
│   │  └─────────┘ └──────────┘ └───────────┘ └────────┘  │      │
│   │  ┌─────────┐ ┌──────────┐ ┌───────────┐ ┌────────┐  │      │
│   │  │Documents│ │ Content  │ │ Templates │ │Comments│  │      │
│   │  └─────────┘ └──────────┘ └───────────┘ └────────┘  │      │
│   │  ┌─────────┐ ┌──────────┐ ┌───────────┐ ┌────────┐  │      │
│   │  │Versions │ │  Locks   │ │   Users   │ │  Tags  │  │      │
│   │  └─────────┘ └──────────┘ └───────────┘ └────────┘  │      │
│   │                                                       │      │
│   │  Full-Text Search: PostgreSQL tsvector               │      │
│   └──────────────────────────────────────────────────────┘      │
│                                                                   │
└───────────────────────────────────────────────────────────────────┘
```

---

## 2. Technology Stack

### 2.1 Backend

| Component | Technology | Version | Justification |
|-----------|-----------|---------|---------------|
| Runtime | Node.js | 20 LTS | Stable, performant, TypeScript-native |
| Framework | NestJS | 10.x | Modular architecture, first-class GraphQL support, dependency injection, scalable patterns |
| Language | TypeScript | 5.x | Type safety across the entire stack, shared types between frontend and backend |
| API | GraphQL (Apollo) | via @nestjs/graphql | Agents fetch exactly what they need; no over-fetching; introspectable schema |
| ORM | Prisma | 5.x | Type-safe database access, excellent migration system, schema-first approach |
| Validation | class-validator + class-transformer | Latest | Request validation, DTO transformation |
| Auth | Passport.js + JWT | Latest | Simple, extensible authentication |

### 2.2 Frontend

| Component | Technology | Version | Justification |
|-----------|-----------|---------|---------------|
| Framework | Next.js | 14.x | SSR for fast initial loads, file-based routing, React Server Components |
| Language | TypeScript | 5.x | Shared types with backend |
| UI Library | Tailwind CSS + shadcn/ui | Latest | Rapid UI development, consistent design system, accessible components |
| State Management | TanStack Query (React Query) | 5.x | Server state management, caching, optimistic updates |
| GraphQL Client | Apollo Client | 3.x | Matches backend Apollo Server, excellent caching |
| Rich Text Editor | TipTap | 2.x | ProseMirror-based, structured JSON output, extensible, collaborative-ready |
| Spreadsheet Grid | AG Grid Community | 31.x | Industry-standard grid, editable, sortable, filterable, performant |
| Slides Viewer | Reveal.js | 5.x | Lightweight presentation renderer, structured input |
| Diagrams | Mermaid.js | 10.x | Text-to-diagram rendering for architecture/flow diagrams |
| Code Highlighting | Prism.js or Shiki | Latest | Syntax highlighting for code blocks in documents |

### 2.3 Database

| Component | Technology | Version | Justification |
|-----------|-----------|---------|---------------|
| Database | PostgreSQL | 16.x | JSONB for flexible content storage, built-in full-text search (tsvector), robust, scalable |
| Migrations | Prisma Migrate | 5.x | Schema versioning, reproducible migrations |

### 2.4 Development & Tooling

| Component | Technology | Justification |
|-----------|-----------|---------------|
| Package Manager | pnpm | Fast, disk-efficient, workspace support for monorepo |
| Monorepo | pnpm workspaces | Shared types between frontend and backend |
| Linting | ESLint + Prettier | Code consistency |
| API Documentation | GraphQL Playground / Apollo Studio | Auto-generated from schema |
| Containerization | Docker + Docker Compose | Consistent dev environment, easy PostgreSQL setup |

---

## 3. Project Structure

```
agent-docs/
├── docker-compose.yml              # PostgreSQL + app services
├── package.json                     # Root workspace config
├── pnpm-workspace.yaml
│
├── packages/
│   └── shared/                      # Shared TypeScript types
│       ├── src/
│       │   ├── types/               # Document, Template, Content types
│       │   └── constants/           # Enums, status values
│       └── package.json
│
├── apps/
│   ├── api/                         # NestJS Backend
│   │   ├── src/
│   │   │   ├── main.ts
│   │   │   ├── app.module.ts
│   │   │   ├── common/              # Guards, interceptors, filters
│   │   │   │   ├── guards/
│   │   │   │   │   └── auth.guard.ts
│   │   │   │   ├── interceptors/
│   │   │   │   └── filters/
│   │   │   ├── modules/
│   │   │   │   ├── auth/
│   │   │   │   │   ├── auth.module.ts
│   │   │   │   │   ├── auth.service.ts
│   │   │   │   │   ├── auth.resolver.ts
│   │   │   │   │   └── strategies/
│   │   │   │   ├── org/
│   │   │   │   │   ├── org.module.ts
│   │   │   │   │   ├── org.service.ts
│   │   │   │   │   ├── org.resolver.ts
│   │   │   │   │   └── dto/
│   │   │   │   ├── team/
│   │   │   │   │   ├── team.module.ts
│   │   │   │   │   ├── team.service.ts
│   │   │   │   │   ├── team.resolver.ts
│   │   │   │   │   └── dto/
│   │   │   │   ├── feature/
│   │   │   │   │   ├── feature.module.ts
│   │   │   │   │   ├── feature.service.ts
│   │   │   │   │   ├── feature.resolver.ts
│   │   │   │   │   └── dto/
│   │   │   │   ├── folder/
│   │   │   │   │   ├── folder.module.ts
│   │   │   │   │   ├── folder.service.ts
│   │   │   │   │   ├── folder.resolver.ts
│   │   │   │   │   └── dto/
│   │   │   │   ├── document/
│   │   │   │   │   ├── document.module.ts
│   │   │   │   │   ├── document.service.ts
│   │   │   │   │   ├── document.resolver.ts
│   │   │   │   │   ├── content.service.ts
│   │   │   │   │   ├── content.resolver.ts
│   │   │   │   │   ├── lock.service.ts
│   │   │   │   │   └── dto/
│   │   │   │   ├── template/
│   │   │   │   │   ├── template.module.ts
│   │   │   │   │   ├── template.service.ts
│   │   │   │   │   ├── template.resolver.ts
│   │   │   │   │   └── dto/
│   │   │   │   ├── comment/
│   │   │   │   │   ├── comment.module.ts
│   │   │   │   │   ├── comment.service.ts
│   │   │   │   │   ├── comment.resolver.ts
│   │   │   │   │   └── dto/
│   │   │   │   ├── version/
│   │   │   │   │   ├── version.module.ts
│   │   │   │   │   ├── version.service.ts
│   │   │   │   │   └── version.resolver.ts
│   │   │   │   └── search/
│   │   │   │       ├── search.module.ts
│   │   │   │       ├── search.service.ts
│   │   │   │       └── search.resolver.ts
│   │   │   └── prisma/
│   │   │       ├── prisma.module.ts
│   │   │       ├── prisma.service.ts
│   │   │       └── schema.prisma
│   │   ├── package.json
│   │   └── tsconfig.json
│   │
│   └── web/                         # Next.js Frontend
│       ├── src/
│       │   ├── app/                  # Next.js App Router
│       │   │   ├── layout.tsx
│       │   │   ├── page.tsx
│       │   │   ├── (auth)/
│       │   │   │   ├── login/
│       │   │   │   └── register/
│       │   │   └── (dashboard)/
│       │   │       ├── layout.tsx    # Sidebar + main area layout
│       │   │       ├── orgs/
│       │   │       ├── teams/
│       │   │       ├── features/
│       │   │       ├── documents/
│       │   │       │   ├── [id]/
│       │   │       │   │   ├── page.tsx      # Document viewer/editor
│       │   │       │   │   ├── comments/
│       │   │       │   │   └── versions/
│       │   │       │   └── new/
│       │   │       ├── templates/
│       │   │       └── search/
│       │   ├── components/
│       │   │   ├── ui/               # shadcn/ui components
│       │   │   ├── layout/
│       │   │   │   ├── Sidebar.tsx
│       │   │   │   ├── Header.tsx
│       │   │   │   └── Breadcrumb.tsx
│       │   │   ├── editors/
│       │   │   │   ├── DocEditor.tsx         # TipTap wrapper
│       │   │   │   ├── SheetEditor.tsx       # AG Grid wrapper
│       │   │   │   └── SlidesViewer.tsx      # Reveal.js wrapper
│       │   │   ├── documents/
│       │   │   │   ├── DocumentCard.tsx
│       │   │   │   ├── DocumentList.tsx
│       │   │   │   └── DocumentStatusBadge.tsx
│       │   │   ├── comments/
│       │   │   │   ├── CommentThread.tsx
│       │   │   │   └── CommentForm.tsx
│       │   │   └── search/
│       │   │       ├── SearchBar.tsx
│       │   │       └── SearchResults.tsx
│       │   ├── lib/
│       │   │   ├── apollo-client.ts
│       │   │   ├── graphql/          # Generated types + queries
│       │   │   └── utils/
│       │   └── hooks/
│       │       ├── useDocument.ts
│       │       ├── useTemplate.ts
│       │       └── useLock.ts
│       ├── package.json
│       └── tsconfig.json
│
└── requirements/                    # This requirements folder
```

---

## 4. Communication Patterns

### 4.1 Agent → Backend

```
Agent (Kiro)
    │
    │  GraphQL over HTTP (POST /graphql)
    │  Auth: API Key in header (X-API-Key)
    │
    ▼
NestJS GraphQL Resolver
    │
    ▼
Service Layer (business logic)
    │
    ▼
Prisma → PostgreSQL
```

- Agents use standard GraphQL queries and mutations
- Authentication via a static API key (simple, no OAuth flow needed for agents)
- All agent requests are attributed to the "Kiro" user identity

### 4.2 Frontend → Backend

```
Next.js Browser
    │
    │  GraphQL over HTTP (POST /graphql)
    │  Auth: JWT in Authorization header
    │
    ▼
NestJS GraphQL Resolver
    │
    ▼
Service Layer
    │
    ▼
Prisma → PostgreSQL
```

- Frontend uses Apollo Client for GraphQL
- Authentication via JWT tokens (login flow)
- Same GraphQL schema serves both agents and humans

### 4.3 Data Flow for Document Creation

```
Agent                    API                     Database
  │                       │                        │
  │  1. getTemplate()     │                        │
  │──────────────────────>│                        │
  │  template structure   │                        │
  │<──────────────────────│                        │
  │                       │                        │
  │  2. createDocument()  │                        │
  │  (template_id,        │                        │
  │   feature_id,         │  3. INSERT document    │
  │   title,              │───────────────────────>│
  │   sections[])         │                        │
  │                       │  4. INSERT content     │
  │                       │     blocks per section │
  │                       │───────────────────────>│
  │                       │                        │
  │                       │  5. INSERT version     │
  │                       │     (initial)          │
  │                       │───────────────────────>│
  │                       │                        │
  │  6. document created  │                        │
  │<──────────────────────│                        │
  │                       │                        │
```

---

## 5. Key Architectural Decisions

### 5.1 GraphQL Over REST

**Decision**: Use GraphQL as the primary API protocol.

**Rationale**:
- Agents can request exactly the fields they need — a document title and status without fetching all content
- Nested queries in a single request: get a feature with all its documents and their statuses
- Strongly typed schema serves as API documentation
- Frontend benefits from the same flexibility — fetch document + comments + version count in one query
- Introspectable — agents can discover the API schema programmatically

### 5.2 JSONB for Content Storage

**Decision**: Store document content as JSONB in PostgreSQL rather than normalized relational tables.

**Rationale**:
- Different document types have different content structures (doc sections vs sheet rows vs slide layouts)
- JSONB allows flexible schema per content type while still being queryable
- PostgreSQL JSONB operators enable querying within content (e.g., find all documents where a table cell contains "payment")
- Avoids an explosion of tables for every possible content variation
- Prisma supports JSONB natively

### 5.3 Monorepo with Shared Types

**Decision**: Use a pnpm workspace monorepo with a shared types package.

**Rationale**:
- TypeScript types for documents, templates, and content blocks are shared between frontend and backend
- Changes to the data model are reflected in both apps immediately
- Single repository to manage, version, and deploy

### 5.4 PostgreSQL Full-Text Search Over Elasticsearch

**Decision**: Use PostgreSQL's built-in full-text search (tsvector/tsquery) instead of a separate search engine.

**Rationale**:
- No additional infrastructure to manage
- Sufficient for ~50 users and thousands of documents
- Supports weighted search (title matches rank higher than content matches)
- Can be upgraded to Elasticsearch later if needed without changing the API

### 5.5 Document Locking Over Real-Time Collaboration

**Decision**: Implement pessimistic locking (one editor at a time) instead of real-time collaborative editing.

**Rationale**:
- Real-time collaboration (OT/CRDT) is extremely complex to implement correctly
- The workflow is sequential: agent writes → human reviews → human edits
- Locking is simple, predictable, and prevents conflicts
- Can be upgraded to optimistic locking or real-time later

### 5.6 Next.js Over Plain React

**Decision**: Use Next.js for the frontend instead of a plain React SPA.

**Rationale**:
- Server-side rendering for fast initial page loads
- File-based routing reduces boilerplate
- API routes available if needed for BFF (Backend for Frontend) patterns
- Built-in image optimization, font optimization
- Industry standard for production React applications

---

## 6. Deployment Architecture (Localhost)

```
Docker Compose
├── postgres:16          # Port 5432
├── api (NestJS)         # Port 4000 (GraphQL endpoint: /graphql)
└── web (Next.js)        # Port 3000
```

### docker-compose.yml structure:

```yaml
services:
  postgres:
    image: postgres:16-alpine
    ports:
      - "5432:5432"
    environment:
      POSTGRES_DB: agentdocs
      POSTGRES_USER: agentdocs
      POSTGRES_PASSWORD: <password>
    volumes:
      - pgdata:/var/lib/postgresql/data

  api:
    build: ./apps/api
    ports:
      - "4000:4000"
    environment:
      DATABASE_URL: postgresql://agentdocs:<password>@postgres:5432/agentdocs
      JWT_SECRET: <secret>
      AGENT_API_KEY: <key>
    depends_on:
      - postgres

  web:
    build: ./apps/web
    ports:
      - "3000:3000"
    environment:
      NEXT_PUBLIC_API_URL: http://localhost:4000/graphql

volumes:
  pgdata:
```

---

## 7. Performance Considerations

### 7.1 Database
- Index all foreign keys (feature_id, folder_id, template_id, document_id)
- GIN index on JSONB content columns for content queries
- GIN index on tsvector columns for full-text search
- Index on (document_id, created_at) for version history queries

### 7.2 API
- DataLoader pattern for N+1 query prevention in GraphQL resolvers
- Pagination on all list queries (cursor-based for documents, offset for comments)
- Response caching for templates (rarely change)

### 7.3 Frontend
- Apollo Client cache for frequently accessed documents
- Lazy loading of editor components (TipTap, AG Grid, Reveal.js)
- Virtual scrolling for large spreadsheet grids
- Debounced auto-save for document editing

---

## 8. Security Considerations

### 8.1 Authentication
- Human users: JWT-based authentication with bcrypt password hashing
- Agent access: Static API key in request header
- All API keys and secrets stored in environment variables, never in code

### 8.2 Input Validation
- All GraphQL inputs validated via class-validator DTOs
- Content sanitization to prevent XSS in rich text content
- SQL injection prevention via Prisma's parameterized queries

### 8.3 Authorization (Future)
- Current: All authenticated users have full access
- Future: Role-based access control at org/team/feature level

### 8.4 Data Protection
- Document locking prevents concurrent edit conflicts
- Version history provides audit trail and rollback capability
- Database backups via PostgreSQL pg_dump
