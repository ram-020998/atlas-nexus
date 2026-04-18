# Phase 1b — Core API — CRUD Resolvers

> **Phase**: 1b of 4b
> **Prerequisites**: Phase 1a complete (monorepo, DB, auth working)
> **Estimated Duration**: 4-5 days
> **Goal**: All GraphQL CRUD resolvers for every entity are functional. Agents can create, read, update, and delete all resources. Pre-built templates are seeded.

---

## Status: ⬜ Not Started

**Tasks Completed**: 0 / 22

---

## Tasks

### 1. Organization Module

- [ ] **1.1** Create `apps/api/src/modules/org/org.module.ts`
- [ ] **1.2** Create `org.service.ts` with:
  - `findOne(id)` — get org by ID with optional relations
  - `findAll()` — list all orgs
  - `create(input)` — create org
  - `update(id, input)` — update org
- [ ] **1.3** Create `org.resolver.ts` with:
  - Query: `organization(id)`, `organizations`
  - Mutation: `createOrganization(input)`, `updateOrganization(id, input)`
  - Field resolvers: `teams`, `templates`
- [ ] **1.4** Create DTOs: `create-org.input.ts`, `update-org.input.ts`
- [ ] **1.5** Create GraphQL object type: `org.model.ts`

**Acceptance Criteria**:
- Can create, read, and update organizations via GraphQL Playground
- `organization(id)` returns org with nested teams

**Files Created**:
- `apps/api/src/modules/org/org.module.ts`
- `apps/api/src/modules/org/org.service.ts`
- `apps/api/src/modules/org/org.resolver.ts`
- `apps/api/src/modules/org/dto/create-org.input.ts`
- `apps/api/src/modules/org/dto/update-org.input.ts`
- `apps/api/src/modules/org/models/org.model.ts`

**Reference**: `requirements/05-api-design.md` § Queries & Mutations — Organization

---

### 2. User Module

- [ ] **2.1** Create `apps/api/src/modules/user/user.module.ts`
- [ ] **2.2** Create `user.service.ts` with:
  - `findOne(id)` — get user by ID
  - `findByEmail(email)` — for auth
  - `findAll(orgId)` — list users in org
  - `create(input)` — create user with bcrypt password hashing
- [ ] **2.3** Create `user.resolver.ts` with:
  - Query: `me` (current user from context), `users(orgId)`
  - Mutation: `createUser(input)`
- [ ] **2.4** Create DTOs and model

**Acceptance Criteria**:
- `me` query returns the authenticated user
- `users(orgId)` lists all users
- `createUser` hashes password and creates user
- Password is never returned in any query

**Files Created**:
- `apps/api/src/modules/user/user.module.ts`
- `apps/api/src/modules/user/user.service.ts`
- `apps/api/src/modules/user/user.resolver.ts`
- `apps/api/src/modules/user/dto/create-user.input.ts`
- `apps/api/src/modules/user/models/user.model.ts`

**Reference**: `requirements/11-authentication.md` § User Management

---

### 3. Team Module

- [ ] **3.1** Create `apps/api/src/modules/team/team.module.ts`
- [ ] **3.2** Create `team.service.ts` with:
  - `findOne(id)` — get team with optional relations
  - `findAll(orgId)` — list teams in org
  - `create(input)` — create team (validate unique name within org)
  - `update(id, input)` — update team
  - `delete(id)` — delete team (cascade)
  - `addMember(teamId, userId, role)` — add team member
  - `removeMember(teamId, userId)` — remove team member
- [ ] **3.3** Create `team.resolver.ts` with:
  - Query: `team(id)`, `teams(orgId)`
  - Mutation: `createTeam`, `updateTeam`, `deleteTeam`, `addTeamMember`, `removeTeamMember`
  - Field resolvers: `org`, `features`, `members`
- [ ] **3.4** Create DTOs, models, and TeamMember model

**Acceptance Criteria**:
- Full CRUD on teams via GraphQL
- Team name uniqueness enforced within org (returns error on duplicate)
- `deleteTeam` cascades to features, folders, documents
- Team members can be added and removed
- `team(id)` returns team with nested features and members

**Files Created**:
- `apps/api/src/modules/team/team.module.ts`
- `apps/api/src/modules/team/team.service.ts`
- `apps/api/src/modules/team/team.resolver.ts`
- `apps/api/src/modules/team/dto/` (create, update, add-member inputs)
- `apps/api/src/modules/team/models/team.model.ts`
- `apps/api/src/modules/team/models/team-member.model.ts`

**Reference**: `requirements/10-folder-and-hierarchy.md` § Team

---

### 4. Feature Module

- [ ] **4.1** Create `apps/api/src/modules/feature/feature.module.ts`
- [ ] **4.2** Create `feature.service.ts` with:
  - `findOne(id)` — get feature with folders and documents
  - `findAll(teamId, status?)` — list features, optionally filter by status
  - `create(input)` — create feature + auto-create root folder with same name
  - `update(id, input)` — update feature (name, description, status)
  - `delete(id)` — delete feature (cascade)
- [ ] **4.3** Create `feature.resolver.ts` with:
  - Query: `feature(id)`, `features(teamId, status?)`
  - Mutation: `createFeature`, `updateFeature`, `deleteFeature`
  - Field resolvers: `team`, `folders`, `documentCount`
- [ ] **4.4** Create DTOs and model
- [ ] **4.5** Implement `documentCount` field resolver — count all documents across all folders in the feature

**Acceptance Criteria**:
- Creating a feature auto-creates a root folder with the same name
- `feature(id)` returns feature with nested folder tree and documents
- `features(teamId, status: active)` filters correctly
- `documentCount` returns accurate count
- Feature name uniqueness enforced within team

**Files Created**:
- `apps/api/src/modules/feature/feature.module.ts`
- `apps/api/src/modules/feature/feature.service.ts`
- `apps/api/src/modules/feature/feature.resolver.ts`
- `apps/api/src/modules/feature/dto/` (create, update inputs)
- `apps/api/src/modules/feature/models/feature.model.ts`

**Reference**: `requirements/10-folder-and-hierarchy.md` § Feature

---

### 5. Folder Module

- [ ] **5.1** Create `apps/api/src/modules/folder/folder.module.ts`
- [ ] **5.2** Create `folder.service.ts` with:
  - `findOne(id)` — get folder with children and documents
  - `findAll(featureId, parentId?)` — list folders, optionally filter by parent
  - `create(input)` — create folder (validate unique name within parent, enforce max depth of 5)
  - `update(id, input)` — update folder (rename, reorder, move to different parent)
  - `delete(id)` — delete folder (cascade to children and documents)
- [ ] **5.3** Create `folder.resolver.ts` with:
  - Query: `folder(id)`, `folders(featureId, parentId?)`
  - Mutation: `createFolder`, `updateFolder`, `deleteFolder`
  - Field resolvers: `feature`, `parent`, `children`, `documents`
- [ ] **5.4** Create DTOs and model
- [ ] **5.5** Implement max nesting depth validation (5 levels) in create/update

**Acceptance Criteria**:
- Folders support nested creation (parent_id)
- `folder(id)` returns folder with children and documents
- Folder name uniqueness enforced within same parent
- Max depth of 5 levels enforced (returns error if exceeded)
- `deleteFolder` cascades to child folders and documents
- Folder reordering works (update order field)

**Files Created**:
- `apps/api/src/modules/folder/folder.module.ts`
- `apps/api/src/modules/folder/folder.service.ts`
- `apps/api/src/modules/folder/folder.resolver.ts`
- `apps/api/src/modules/folder/dto/` (create, update inputs)
- `apps/api/src/modules/folder/models/folder.model.ts`

**Reference**: `requirements/10-folder-and-hierarchy.md` § Folder

---

### 6. Template Module

- [ ] **6.1** Create `apps/api/src/modules/template/template.module.ts`
- [ ] **6.2** Create `template.service.ts` with:
  - `findOne(id)` — get template with tags
  - `findAll(orgId, teamId?, type?, tags?, name?)` — list templates with filters
  - `create(input)` — create template with tags
  - `update(id, input)` — update template schema and tags (replace tags on update)
  - `delete(id)` — delete template
- [ ] **6.3** Create `template.resolver.ts` with:
  - Query: `template(id)`, `templates(orgId, teamId?, type?, tags?, name?)`
  - Mutation: `createTemplate`, `updateTemplate`, `deleteTemplate`
  - Field resolvers: `tags` (resolve from TemplateTag join table as string array), `creator`
- [ ] **6.4** Create DTOs and model
- [ ] **6.5** Implement tag management: on create/update, sync TemplateTag records

**Acceptance Criteria**:
- Templates can be created at org level (teamId: null) or team level
- `templates(orgId, name: "Design Document")` finds by name
- `templates(orgId, tags: ["security"])` filters by tags
- `templates(orgId, type: doc)` filters by type
- Tags are returned as a `[String!]!` array, not as TemplateTag objects
- Template schema (JSONB) is stored and returned correctly

**Files Created**:
- `apps/api/src/modules/template/template.module.ts`
- `apps/api/src/modules/template/template.service.ts`
- `apps/api/src/modules/template/template.resolver.ts`
- `apps/api/src/modules/template/dto/` (create, update inputs)
- `apps/api/src/modules/template/models/template.model.ts`

**Reference**: `requirements/06-template-system.md` § Template Lifecycle

---

### 7. Document & Content Module

- [ ] **7.1** Create `apps/api/src/modules/document/document.module.ts`
- [ ] **7.2** Create `document.service.ts` with:
  - `findOne(id)` — get document with contents, comments count, lock, links
  - `findAll(folderId?, filter?, sort?, pagination?)` — list documents with filtering
  - `create(input)` — create document + content blocks in a transaction
    - If `templateId` provided, validate sections against template schema (advisory warnings, not blocking)
    - Create Content records for each section in `input.sections`
    - Create initial ContentVersion for each content block
  - `update(id, input)` — update document metadata (title, status, metadata)
  - `delete(id)` — delete document (cascade)
- [ ] **7.3** Create `content.service.ts` with:
  - `findOne(documentId, sectionKey)` — get specific section
  - `findAll(documentId)` — get all sections for a document
  - `create(documentId, input)` — add a new section to a document
  - `update(documentId, sectionKey, input)` — update section data + create ContentVersion
  - `delete(documentId, sectionKey)` — remove a section
- [ ] **7.4** Create `document.resolver.ts` with:
  - Query: `document(id)`, `documents(folderId?, filter?, sort?, pagination?)`
  - Mutation: `createDocument`, `updateDocument`, `deleteDocument`
  - Field resolvers: `folder`, `template`, `creator`, `contents`, `comments`, `commentCount`, `lock`, `links`, `versionCount`
- [ ] **7.5** Create `content.resolver.ts` with:
  - Query: `content(documentId, sectionKey)`, `contentVersions(contentId, pagination?)`
  - Mutation: `addContent`, `updateContent`, `deleteContent`, `restoreContentVersion`
- [ ] **7.6** Create all DTOs:
  - `CreateDocumentInput` (with nested `CreateContentInput[]`)
  - `UpdateDocumentInput`
  - `DocumentFilterInput` (type, status, createdBy, featureId, teamId, templateId, metadata)
  - `DocumentSortInput` (field, direction)
  - `PaginationInput` (limit, offset)
  - `CreateContentInput` (sectionKey, contentType, data, order)
  - `UpdateContentInput` (data, changeNote)
- [ ] **7.7** Create models:
  - `DocumentModel` with `PaginatedDocuments` wrapper
  - `ContentModel`
  - `ContentVersionModel`
- [ ] **7.8** Implement document filtering with JSONB metadata queries:
  - Use Prisma's `JsonFilter` for metadata containment queries
  - Support filtering by type, status, createdBy, featureId, teamId, templateId
  - For `featureId` filter: join through folders to find all documents in a feature
  - For `teamId` filter: join through features and folders

**Acceptance Criteria**:
- Agent can create a document with multiple sections in one mutation
- `createDocument` with `templateId` validates sections and returns warnings for missing required sections
- `document(id)` returns full document with all contents, comment count, lock status, and links
- `documents(filter: { type: doc, status: draft, featureId: "..." })` filters correctly
- `documents(sort: { field: "updatedAt", direction: desc })` sorts correctly
- `documents(pagination: { limit: 10, offset: 0 })` paginates with `total` and `hasMore`
- `content(documentId, sectionKey)` returns a single section
- `updateContent` creates a ContentVersion before updating
- `restoreContentVersion` restores old data and creates a new version of current state
- `deleteDocument` cascades to contents, versions, comments, locks, links

**Files Created**:
- `apps/api/src/modules/document/document.module.ts`
- `apps/api/src/modules/document/document.service.ts`
- `apps/api/src/modules/document/document.resolver.ts`
- `apps/api/src/modules/document/content.service.ts`
- `apps/api/src/modules/document/content.resolver.ts`
- `apps/api/src/modules/document/dto/` (all input DTOs)
- `apps/api/src/modules/document/models/` (document, content, content-version, paginated models)

**Reference**: `requirements/05-api-design.md` § Agent-Specific API Patterns, `requirements/08-document-management.md` § Document Creation

---

### 8. Seed Pre-Built Templates

- [ ] **8.1** Extend `apps/api/prisma/seed.ts` to create all 10 pre-built templates:
  1. Specification Document (doc)
  2. Feature Breakdown (sheet)
  3. Design Document (doc)
  4. Spike Document (doc)
  5. Performance Analysis (doc)
  6. Security Review (doc)
  7. Implementation Plan (doc)
  8. Feature Mockup Presentation (slides)
  9. Sprint Retrospective (doc)
  10. Release Notes (doc)
- [ ] **8.2** Each template must include the full schema (sections/columns/slides) as defined in requirements
- [ ] **8.3** Each template must have appropriate tags
- [ ] **8.4** Run seed and verify all templates are queryable via GraphQL

**Acceptance Criteria**:
- `templates(orgId)` returns all 10 templates
- Each template has a valid schema with sections/columns
- `templates(orgId, name: "Design Document")` returns the design doc template with full schema
- `templates(orgId, tags: ["security"])` returns the Security Review template
- Running seed multiple times doesn't create duplicates

**Files Modified**:
- `apps/api/prisma/seed.ts`

**Reference**: `requirements/06-template-system.md` § Pre-Built Template Library

---

### 9. Verify GraphQL Playground

- [ ] **9.1** Verify all queries work in GraphQL Playground with JWT auth
- [ ] **9.2** Verify all queries work with API key auth (X-API-Key header)
- [ ] **9.3** Test the full agent workflow:
  1. Fetch templates → `templates(orgId, name: "Design Document")`
  2. Create a feature → `createFeature(input)`
  3. Create a document from template → `createDocument(input)` with sections
  4. Read the document → `document(id)` with all contents
  5. Read a specific section → `content(documentId, sectionKey)`
  6. Update a section → `updateContent(documentId, sectionKey, input)`
  7. List documents → `documents(filter: { featureId, type: doc })`

**Acceptance Criteria**:
- All 7 steps of the agent workflow execute successfully
- Responses match the expected GraphQL schema
- No N+1 query issues visible in logs (basic check — full optimization in Phase 3b)

---

## Phase 1b Completion Checklist

When all tasks above are `[x]`, verify:

- [ ] All entity CRUD operations work via GraphQL Playground
- [ ] Document creation with template validation works
- [ ] Section-level content read/write works
- [ ] Document filtering by type, status, feature, team works
- [ ] Pagination returns correct `total` and `hasMore`
- [ ] 10 pre-built templates are seeded and queryable
- [ ] Full agent workflow (fetch template → create doc → read → update) works end-to-end

**When complete**: Update `00-index.md` → Phase 1b status to ✅, then proceed to Phase 1c.
