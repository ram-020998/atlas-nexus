# 12 — Build Phases

## 1. Overview

AgentDocs is built in four phases, each delivering a usable increment. Phase 1 alone covers the core agent workflow — agents can create and read documents from day one. Subsequent phases add editing, collaboration, and polish.

**Total estimated timeline: 8-10 weeks**

---

## 2. Phase 1 — Foundation & Agent API (Weeks 1-3)

### Goal
Agents can create, read, and search documents. Humans can view documents in the web UI. The core data model, API, and rendering layer are functional.

### Deliverables

#### Week 1: Project Setup & Data Layer
- [ ] Initialize monorepo (pnpm workspaces, shared types package)
- [ ] Set up NestJS backend with GraphQL (Apollo)
- [ ] Set up Prisma with PostgreSQL schema (all entities from data model)
- [ ] Docker Compose for PostgreSQL
- [ ] Run migrations, verify schema
- [ ] Seed script: default org, admin user, Kiro agent user, API key
- [ ] Auth guard: JWT for humans, API key for agents
- [ ] Login endpoint (`POST /auth/login`)

#### Week 2: Core API — CRUD Operations
- [ ] Organization CRUD resolvers
- [ ] Team CRUD resolvers + team members
- [ ] Feature CRUD resolvers (with auto-created root folder)
- [ ] Folder CRUD resolvers (nested folders)
- [ ] Template CRUD resolvers (with tag support)
- [ ] Document CRUD resolvers (create with sections, read with contents)
- [ ] Content CRUD resolvers (section-level read/write)
- [ ] Seed pre-built templates (Design Doc, Spec, Breakdown, Spike, etc.)
- [ ] GraphQL Playground accessible for testing

#### Week 3: Frontend — Read-Only Views
- [ ] Initialize Next.js app with App Router
- [ ] Apollo Client setup (connecting to backend GraphQL)
- [ ] Layout: Header, Sidebar, Main content area
- [ ] Sidebar: Team → Feature → Folder → Document tree (lazy loaded)
- [ ] Document page: Detect type, render appropriate view
- [ ] Doc view: Render rich text content (read-only TipTap or Markdown renderer)
- [ ] Sheet view: Render table content (read-only AG Grid)
- [ ] Slides view: Render presentation (read-only Reveal.js)
- [ ] Diagram rendering (Mermaid.js)
- [ ] Code block rendering (syntax highlighting)
- [ ] Login page + auth flow (JWT storage, redirect on 401)
- [ ] Template library page (browse templates)

### Phase 1 Exit Criteria
- ✅ Agent can authenticate via API key
- ✅ Agent can fetch templates
- ✅ Agent can create documents from templates with structured content
- ✅ Agent can read documents and specific sections
- ✅ Agent can list documents by feature, type, status
- ✅ Human can log in and browse teams → features → documents
- ✅ Human can view doc, sheet, and slides content in the browser
- ✅ Pre-built templates are available

---

## 3. Phase 2 — Editing & Collaboration (Weeks 4-6)

### Goal
Humans can edit documents in the browser. Document locking prevents conflicts. Comments enable review workflows. Version history tracks all changes.

### Deliverables

#### Week 4: Document Editing
- [ ] Document locking API (acquire, release, force release, expiry)
- [ ] Lock status display in UI (who has it locked, expiry countdown)
- [ ] Doc editor: TipTap integration with full toolbar (bold, italic, headings, lists, links, code)
- [ ] TipTap JSON output → Content.data storage
- [ ] Edit mode toggle (view ↔ edit) with lock acquisition
- [ ] Auto-save on blur + manual save button
- [ ] Sheet editor: AG Grid editable mode (cell editing, row add/delete)
- [ ] AG Grid changes → Content.data storage
- [ ] Auto-save on cell edit (debounced)
- [ ] Table sections within doc-type documents (inline AG Grid)

#### Week 5: Version History & Comments
- [ ] ContentVersion creation on every content update
- [ ] Version history API (list versions, get version data)
- [ ] Version history UI: list of versions with author, timestamp, change note
- [ ] Version detail view: render old version content in read-only mode
- [ ] Restore version functionality
- [ ] Comments API (create, reply, resolve, delete)
- [ ] Comments tab on document page
- [ ] Threaded comment display
- [ ] Comment form (add comment, reply)
- [ ] Resolve/unresolve toggle
- [ ] Comment count badge on document cards

#### Week 6: Document Status & External Links
- [ ] Document status workflow (draft → in_review → approved → archived)
- [ ] Status change dropdown in document toolbar
- [ ] Status badge on document cards and list views
- [ ] External links API (create, delete)
- [ ] External links display in document header
- [ ] Link type icons (Jira, GitHub, Figma, etc.)
- [ ] Document metadata editing (sprint, story, custom fields)
- [ ] Breadcrumb navigation (Org > Team > Feature > Folder > Document)

### Phase 2 Exit Criteria
- ✅ Human can edit doc-type documents with rich text editor
- ✅ Human can edit sheet-type documents with spreadsheet grid
- ✅ Document locking prevents concurrent edits
- ✅ Every edit creates a version history entry
- ✅ Users can view and restore previous versions
- ✅ Users can add, reply to, and resolve comments
- ✅ Documents have status badges and status transitions
- ✅ External links can be attached to documents

---

## 4. Phase 3 — Search & Agent Power Features (Weeks 7-8)

### Goal
Full-text search across all documents. Metadata-based filtering. Agent retrieval patterns are optimized.

### Deliverables

#### Week 7: Search
- [ ] PostgreSQL full-text search setup (tsvector triggers on documents and contents)
- [ ] Search API (GraphQL query with filters)
- [ ] Search results with highlighting (ts_headline)
- [ ] Global search bar in header (Cmd+K shortcut)
- [ ] Search results page with filters (type, status, team, feature)
- [ ] Search result cards with snippets and score
- [ ] Metadata JSONB queries (filter by sprint, story, custom fields)
- [ ] Document filtering on list views (by type, status, creator)
- [ ] Sorting on document lists (by title, date, status)

#### Week 8: Agent Optimizations & Template Enhancements
- [ ] Section-level content retrieval (agent reads one section, not full doc)
- [ ] Feature context query (all docs for a feature in one request)
- [ ] DataLoader implementation for N+1 prevention on all resolvers
- [ ] Query complexity limiting (depth, complexity score)
- [ ] Rate limiting (100/min humans, 300/min agents)
- [ ] Template tagging improvements (multi-tag search, tag autocomplete)
- [ ] Template scoping (org-level vs team-level resolution)
- [ ] Agent can create templates via API
- [ ] Pagination on all list endpoints (documents, comments, versions, search)

### Phase 3 Exit Criteria
- ✅ Full-text search works across all document types and content
- ✅ Search results are ranked and highlighted
- ✅ Agents can filter documents by any metadata field
- ✅ Agents can read specific sections without loading full documents
- ✅ API performance is optimized (DataLoader, pagination, rate limiting)
- ✅ Templates support org-level and team-level scoping with tags

---

## 5. Phase 4 — Polish & Production Readiness (Weeks 9-10)

### Goal
UI polish, error handling, edge cases, documentation, and deployment readiness.

### Deliverables

#### Week 9: UI Polish & UX
- [ ] Responsive sidebar (collapse to icons on narrow screens)
- [ ] Loading states and skeleton screens for all pages
- [ ] Error boundaries and user-friendly error messages
- [ ] Empty states (no teams, no features, no documents)
- [ ] Confirmation dialogs for destructive actions (delete team, feature, document)
- [ ] Toast notifications for success/error feedback
- [ ] Keyboard shortcuts (Cmd+K search, Cmd+S save, Escape exit edit)
- [ ] Document card grid view and list view toggle
- [ ] Feature status badges and filtering
- [ ] User avatar (initials-based) in header and comments
- [ ] Agent indicator (🤖) on agent-created content

#### Week 10: Documentation & Deployment
- [ ] API documentation (GraphQL schema is self-documenting via Playground)
- [ ] Agent integration guide: how to connect Kiro to AgentDocs
- [ ] Template authoring guide: how to create custom templates
- [ ] User guide: navigating, editing, commenting, searching
- [ ] Docker Compose production configuration
- [ ] Environment variable documentation
- [ ] Database backup script (pg_dump)
- [ ] Health check endpoint
- [ ] Startup validation (DB connection, required env vars)
- [ ] README with setup instructions

### Phase 4 Exit Criteria
- ✅ UI is polished with proper loading, error, and empty states
- ✅ All destructive actions have confirmation dialogs
- ✅ Keyboard shortcuts work
- ✅ Documentation covers API, agent integration, templates, and user guide
- ✅ Docker Compose starts the full stack with one command
- ✅ System is ready for team-wide use

---

## 6. Future Enhancements (Post-Launch)

These are explicitly out of scope for the initial build but documented for future planning:

| Enhancement | Description | Priority |
|-------------|-------------|----------|
| **RBAC** | Role-based access control (admin, lead, member, viewer) | High |
| **Inline comments** | Anchored comments on specific paragraphs/cells | High |
| **Real-time collaboration** | CRDT/OT-based concurrent editing | Medium |
| **Notifications** | Email/in-app notifications for comments, status changes | Medium |
| **Export** | Export documents to .docx, .xlsx, .pptx, .pdf | Medium |
| **Import** | Import existing Google Docs/Sheets into AgentDocs | Medium |
| **Webhooks** | Notify external systems on document events | Medium |
| **Template versioning** | Version templates so documents reference a specific version | Low |
| **Custom status workflows** | Per-template status transitions (e.g., spike: draft → completed) | Low |
| **Audit log** | Detailed activity log for compliance | Low |
| **Semantic search** | AI-powered search using embeddings | Low |
| **Slides editing** | Full slide editor (currently read-only) | Low |
| **Mobile UI** | Responsive mobile interface | Low |
| **Multi-org** | Support multiple organizations in one deployment | Low |
| **SSO/SAML** | Enterprise single sign-on | Low |
| **File attachments** | Upload images, PDFs, and other files to documents | Medium |
| **Jira integration** | Two-way sync between AgentDocs and Jira | High |
| **GitHub integration** | Link PRs, auto-update docs on merge | Medium |

---

## 7. Risk Mitigation

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| TipTap complexity (custom extensions) | Medium | High | Start with default extensions, customize incrementally |
| AG Grid learning curve | Low | Medium | Use community edition, follow official examples |
| Reveal.js integration with React | Medium | Low | Use react-reveal or render in an iframe |
| PostgreSQL FTS performance at scale | Low | Medium | Monitor query times, migrate to Elasticsearch if needed |
| GraphQL query complexity attacks | Medium | Medium | Implement depth/complexity limits in Phase 3 |
| Lock expiry edge cases | Medium | Low | Conservative 30-min expiry, force-release as escape hatch |
| Prisma JSONB limitations | Low | Medium | Use raw SQL for complex JSONB queries if needed |

---

## 8. Definition of Done (Per Phase)

Each phase is considered done when:

1. All deliverables are implemented and functional
2. API endpoints are testable via GraphQL Playground
3. Frontend pages render correctly with real data
4. No critical bugs or data loss scenarios
5. Docker Compose starts the full stack successfully
6. Agent can perform its core workflows (create, read, search) without errors
