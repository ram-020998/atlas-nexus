# 04 — Data Model

## 1. Overview

The AgentDocs data model is designed around two principles:
1. **Relational structure for hierarchy and relationships** — Orgs, teams, features, folders, documents are normalized relational entities.
2. **JSONB for flexible content** — Document content, template schemas, and metadata use PostgreSQL JSONB to accommodate varying structures across document types.

All schemas are defined using Prisma schema language and map directly to PostgreSQL tables.

---

## 2. Entity Relationship Diagram

```
┌──────────────┐
│ Organization │
└──────┬───────┘
       │ 1:N
       ▼
┌──────────────┐     ┌──────────────┐
│     Team     │────>│  TeamMember  │────>┌──────┐
└──────┬───────┘     └──────────────┘     │ User │
       │ 1:N                              └──┬───┘
       ▼                                     │
┌──────────────┐                             │
│   Feature    │                             │
└──────┬───────┘                             │
       │ 1:N                                 │
       ▼                                     │
┌──────────────┐                             │
│    Folder    │◄─── (self-referencing       │
└──────┬───────┘      parent_id)             │
       │ 1:N                                 │
       ▼                                     │
┌──────────────┐     ┌──────────────┐        │
│   Document   │────>│   Content    │        │
└──────┬───────┘     └──────┬───────┘        │
       │                    │ 1:N             │
       │              ┌─────▼──────┐          │
       │              │ContentVersion│         │
       │              └────────────┘          │
       │                                      │
       ├────>┌──────────────┐                 │
       │     │   Comment    │─────────────────┘
       │     └──────────────┘
       │
       ├────>┌──────────────┐
       │     │ DocumentLock │
       │     └──────────────┘
       │
       └────>┌──────────────┐
             │ExternalLink  │
             └──────────────┘

┌──────────────┐     ┌──────────────┐
│   Template   │────>│  TemplateTag │
└──────────────┘     └──────────────┘
```

---

## 3. Complete Prisma Schema

```prisma
// prisma/schema.prisma

generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

// ============================================================
// ORGANIZATION HIERARCHY
// ============================================================

model Organization {
  id          String   @id @default(uuid())
  name        String
  description String?
  settings    Json     @default("{}")
  createdAt   DateTime @default(now()) @map("created_at")
  updatedAt   DateTime @updatedAt @map("updated_at")

  teams     Team[]
  templates Template[]
  users     User[]

  @@map("organizations")
}

model Team {
  id          String   @id @default(uuid())
  orgId       String   @map("org_id")
  name        String
  description String?
  createdAt   DateTime @default(now()) @map("created_at")
  updatedAt   DateTime @updatedAt @map("updated_at")

  org      Organization @relation(fields: [orgId], references: [id], onDelete: Cascade)
  features Feature[]
  members  TeamMember[]

  @@unique([orgId, name])
  @@map("teams")
}

model TeamMember {
  id     String @id @default(uuid())
  teamId String @map("team_id")
  userId String @map("user_id")
  role   String @default("member") // "lead", "member"

  team Team @relation(fields: [teamId], references: [id], onDelete: Cascade)
  user User @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@unique([teamId, userId])
  @@map("team_members")
}

model Feature {
  id          String   @id @default(uuid())
  teamId      String   @map("team_id")
  name        String
  description String?
  status      String   @default("active") // "active", "completed", "archived"
  createdAt   DateTime @default(now()) @map("created_at")
  updatedAt   DateTime @updatedAt @map("updated_at")

  team    Team     @relation(fields: [teamId], references: [id], onDelete: Cascade)
  folders Folder[]

  @@unique([teamId, name])
  @@map("features")
}

model Folder {
  id        String   @id @default(uuid())
  featureId String   @map("feature_id")
  parentId  String?  @map("parent_id")
  name      String
  order     Int      @default(0)
  createdAt DateTime @default(now()) @map("created_at")
  updatedAt DateTime @updatedAt @map("updated_at")

  feature  Feature    @relation(fields: [featureId], references: [id], onDelete: Cascade)
  parent   Folder?    @relation("FolderTree", fields: [parentId], references: [id], onDelete: Cascade)
  children Folder[]   @relation("FolderTree")
  documents Document[]

  @@unique([featureId, parentId, name])
  @@map("folders")
}

// ============================================================
// DOCUMENTS
// ============================================================

model Document {
  id          String   @id @default(uuid())
  folderId    String   @map("folder_id")
  templateId  String?  @map("template_id")
  title       String
  type        String   // "doc", "sheet", "slides"
  status      String   @default("draft") // "draft", "in_review", "approved", "archived"
  metadata    Json     @default("{}") // flexible metadata: sprint, epic, priority, etc.
  createdBy   String   @map("created_by")
  createdAt   DateTime @default(now()) @map("created_at")
  updatedAt   DateTime @updatedAt @map("updated_at")

  folder    Folder         @relation(fields: [folderId], references: [id], onDelete: Cascade)
  template  Template?      @relation(fields: [templateId], references: [id], onDelete: SetNull)
  creator   User           @relation("DocumentCreator", fields: [createdBy], references: [id])
  contents  Content[]
  comments  Comment[]
  lock      DocumentLock?
  links     ExternalLink[]

  // Full-text search vector
  searchVector Unsupported("tsvector")?

  @@index([folderId])
  @@index([templateId])
  @@index([type])
  @@index([status])
  @@index([createdBy])
  @@map("documents")
}

model Content {
  id          String   @id @default(uuid())
  documentId  String   @map("document_id")
  sectionKey  String   @map("section_key") // maps to template section key
  contentType String   @map("content_type") // "richtext", "table", "diagram", "code", "slide"
  data        Json     // the actual content — structure depends on contentType
  order       Int      @default(0)
  createdAt   DateTime @default(now()) @map("created_at")
  updatedAt   DateTime @updatedAt @map("updated_at")

  document Document         @relation(fields: [documentId], references: [id], onDelete: Cascade)
  versions ContentVersion[]

  // Full-text search vector for content
  searchVector Unsupported("tsvector")?

  @@unique([documentId, sectionKey])
  @@index([documentId])
  @@map("contents")
}

model ContentVersion {
  id        String   @id @default(uuid())
  contentId String   @map("content_id")
  data      Json     // snapshot of content data at this version
  changedBy String   @map("changed_by")
  changeNote String? @map("change_note")
  createdAt DateTime @default(now()) @map("created_at")

  content Content @relation(fields: [contentId], references: [id], onDelete: Cascade)
  author  User    @relation(fields: [changedBy], references: [id])

  @@index([contentId, createdAt])
  @@map("content_versions")
}

// ============================================================
// COLLABORATION
// ============================================================

model Comment {
  id         String   @id @default(uuid())
  documentId String   @map("document_id")
  parentId   String?  @map("parent_id") // for threaded replies
  authorId   String   @map("author_id")
  body       String
  resolved   Boolean  @default(false)
  createdAt  DateTime @default(now()) @map("created_at")
  updatedAt  DateTime @updatedAt @map("updated_at")

  document Document  @relation(fields: [documentId], references: [id], onDelete: Cascade)
  author   User      @relation(fields: [authorId], references: [id])
  parent   Comment?  @relation("CommentThread", fields: [parentId], references: [id], onDelete: Cascade)
  replies  Comment[] @relation("CommentThread")

  @@index([documentId])
  @@index([parentId])
  @@map("comments")
}

model DocumentLock {
  id         String   @id @default(uuid())
  documentId String   @unique @map("document_id")
  lockedBy   String   @map("locked_by")
  lockedAt   DateTime @default(now()) @map("locked_at")
  expiresAt  DateTime @map("expires_at") // auto-expire after 30 minutes

  document Document @relation(fields: [documentId], references: [id], onDelete: Cascade)
  user     User     @relation(fields: [lockedBy], references: [id])

  @@map("document_locks")
}

// ============================================================
// EXTERNAL LINKS
// ============================================================

model ExternalLink {
  id         String   @id @default(uuid())
  documentId String   @map("document_id")
  title      String   // "Jira Ticket", "GitHub PR", "Figma Design"
  url        String
  linkType   String   @map("link_type") // "jira", "github", "figma", "confluence", "other"
  createdAt  DateTime @default(now()) @map("created_at")

  document Document @relation(fields: [documentId], references: [id], onDelete: Cascade)

  @@index([documentId])
  @@map("external_links")
}

// ============================================================
// TEMPLATES
// ============================================================

model Template {
  id          String   @id @default(uuid())
  orgId       String   @map("org_id")
  teamId      String?  @map("team_id") // null = org-level template
  name        String
  description String?
  type        String   // "doc", "sheet", "slides"
  schema      Json     // defines sections/columns/slides structure
  createdBy   String   @map("created_by")
  createdAt   DateTime @default(now()) @map("created_at")
  updatedAt   DateTime @updatedAt @map("updated_at")

  org       Organization @relation(fields: [orgId], references: [id], onDelete: Cascade)
  creator   User         @relation("TemplateCreator", fields: [createdBy], references: [id])
  documents Document[]
  tags      TemplateTag[]

  @@index([orgId])
  @@index([teamId])
  @@index([type])
  @@map("templates")
}

model TemplateTag {
  id         String @id @default(uuid())
  templateId String @map("template_id")
  tag        String

  template Template @relation(fields: [templateId], references: [id], onDelete: Cascade)

  @@unique([templateId, tag])
  @@index([tag])
  @@map("template_tags")
}

// ============================================================
// USERS & AUTH
// ============================================================

model User {
  id        String   @id @default(uuid())
  orgId     String   @map("org_id")
  email     String   @unique
  name      String
  password  String   // bcrypt hashed
  isAgent   Boolean  @default(false) @map("is_agent") // true for the "Kiro" agent user
  apiKey    String?  @unique @map("api_key") // for agent authentication
  createdAt DateTime @default(now()) @map("created_at")
  updatedAt DateTime @updatedAt @map("updated_at")

  organization    Organization     @relation(fields: [orgId], references: [id])
  teamMemberships TeamMember[]
  createdDocuments Document[]      @relation("DocumentCreator")
  createdTemplates Template[]      @relation("TemplateCreator")
  comments        Comment[]
  locks           DocumentLock[]
  contentVersions ContentVersion[]

  @@map("users")
}
```

---

## 4. Content Data Structures (JSONB)

### 4.1 Rich Text Content (for doc-type sections)

Stored in `Content.data` when `contentType = "richtext"`. Uses TipTap/ProseMirror JSON format:

```json
{
  "type": "doc",
  "content": [
    {
      "type": "heading",
      "attrs": { "level": 2 },
      "content": [{ "type": "text", "text": "Overview" }]
    },
    {
      "type": "paragraph",
      "content": [
        { "type": "text", "text": "This feature implements user authentication via email and password." }
      ]
    },
    {
      "type": "bulletList",
      "content": [
        {
          "type": "listItem",
          "content": [
            {
              "type": "paragraph",
              "content": [{ "type": "text", "text": "Support email/password login" }]
            }
          ]
        },
        {
          "type": "listItem",
          "content": [
            {
              "type": "paragraph",
              "content": [{ "type": "text", "text": "JWT token-based session management" }]
            }
          ]
        }
      ]
    }
  ]
}
```

### 4.2 Table Content (for sheet-type documents and table sections)

Stored in `Content.data` when `contentType = "table"`:

```json
{
  "columns": [
    { "key": "story", "title": "User Story", "type": "text", "width": 300 },
    { "key": "task", "title": "Task", "type": "text", "width": 250 },
    { "key": "estimate", "title": "Estimate (pts)", "type": "number", "width": 120 },
    { "key": "status", "title": "Status", "type": "select", "options": ["todo", "in_progress", "done"], "width": 120 },
    { "key": "assignee", "title": "Assignee", "type": "text", "width": 150 }
  ],
  "rows": [
    {
      "id": "row-1",
      "story": "User Login",
      "task": "Create login API endpoint",
      "estimate": 3,
      "status": "in_progress",
      "assignee": "Ravi"
    },
    {
      "id": "row-2",
      "story": "User Login",
      "task": "Implement JWT token generation",
      "estimate": 2,
      "status": "todo",
      "assignee": ""
    }
  ]
}
```

### 4.3 Slide Content (for slides-type documents)

Stored in `Content.data` when `contentType = "slide"`:

```json
{
  "slideNumber": 1,
  "layout": "title-content",
  "title": "Login Feature - Technical Design",
  "subtitle": "Sprint 24 | Auth Team",
  "content": [
    {
      "type": "bulletList",
      "items": [
        "Email/password authentication",
        "JWT-based session management",
        "Rate limiting on login endpoint"
      ]
    }
  ],
  "notes": "Presenter notes go here",
  "background": "#ffffff"
}
```

### 4.4 Diagram Content

Stored in `Content.data` when `contentType = "diagram"`:

```json
{
  "diagramType": "mermaid",
  "source": "sequenceDiagram\n    Client->>API: POST /auth/login\n    API->>DB: Validate credentials\n    DB-->>API: User record\n    API-->>Client: JWT token",
  "caption": "Login Authentication Flow"
}
```

### 4.5 Code Block Content

Stored in `Content.data` when `contentType = "code"`:

```json
{
  "language": "typescript",
  "code": "async function login(email: string, password: string): Promise<AuthToken> {\n  const user = await userService.findByEmail(email);\n  if (!user || !await bcrypt.compare(password, user.password)) {\n    throw new UnauthorizedException();\n  }\n  return this.jwtService.sign({ sub: user.id });\n}",
  "filename": "auth.service.ts",
  "caption": "Login service implementation"
}
```

---

## 5. Template Schema Structure

### 5.1 Doc Template Schema

```json
{
  "sections": [
    {
      "key": "overview",
      "title": "Overview",
      "contentType": "richtext",
      "required": true,
      "description": "High-level description of the feature or change"
    },
    {
      "key": "technical_changes",
      "title": "Technical Changes",
      "contentType": "richtext",
      "required": true,
      "description": "Detailed technical changes to be made"
    },
    {
      "key": "api_changes",
      "title": "API Changes",
      "contentType": "table",
      "required": false,
      "columns": [
        { "key": "endpoint", "title": "Endpoint", "type": "text" },
        { "key": "method", "title": "Method", "type": "select", "options": ["GET", "POST", "PUT", "PATCH", "DELETE"] },
        { "key": "change", "title": "Change Description", "type": "text" },
        { "key": "breaking", "title": "Breaking?", "type": "select", "options": ["Yes", "No"] }
      ]
    },
    {
      "key": "architecture_diagram",
      "title": "Architecture Diagram",
      "contentType": "diagram",
      "required": false
    },
    {
      "key": "risks",
      "title": "Risks & Mitigations",
      "contentType": "table",
      "required": true,
      "columns": [
        { "key": "risk", "title": "Risk", "type": "text" },
        { "key": "severity", "title": "Severity", "type": "select", "options": ["Low", "Medium", "High", "Critical"] },
        { "key": "mitigation", "title": "Mitigation", "type": "text" }
      ]
    }
  ]
}
```

### 5.2 Sheet Template Schema

```json
{
  "columns": [
    { "key": "story_id", "title": "Story ID", "type": "text", "width": 100 },
    { "key": "story_title", "title": "Story Title", "type": "text", "width": 250 },
    { "key": "task", "title": "Task", "type": "text", "width": 300 },
    { "key": "estimate", "title": "Estimate (pts)", "type": "number", "width": 120 },
    { "key": "priority", "title": "Priority", "type": "select", "options": ["P0", "P1", "P2", "P3"], "width": 100 },
    { "key": "assignee", "title": "Assignee", "type": "text", "width": 150 },
    { "key": "status", "title": "Status", "type": "select", "options": ["Backlog", "Ready", "In Progress", "Done"], "width": 120 },
    { "key": "notes", "title": "Notes", "type": "text", "width": 300 }
  ],
  "defaultSort": { "key": "priority", "direction": "asc" },
  "frozenColumns": 2
}
```

### 5.3 Slides Template Schema

```json
{
  "slides": [
    {
      "key": "title_slide",
      "layout": "title",
      "title": "{{document.title}}",
      "subtitle": "{{document.metadata.team}} | {{document.metadata.sprint}}",
      "required": true
    },
    {
      "key": "overview",
      "layout": "title-content",
      "title": "Overview",
      "contentType": "bulletList",
      "required": true
    },
    {
      "key": "architecture",
      "layout": "title-content",
      "title": "Architecture",
      "contentType": "diagram",
      "required": false
    },
    {
      "key": "timeline",
      "layout": "title-content",
      "title": "Timeline",
      "contentType": "table",
      "required": false
    }
  ],
  "theme": {
    "primaryColor": "#1a73e8",
    "fontFamily": "Inter"
  }
}
```

---

## 6. Indexes and Performance

### 6.1 Database Indexes

```sql
-- Hierarchy navigation
CREATE INDEX idx_teams_org_id ON teams(org_id);
CREATE INDEX idx_features_team_id ON features(team_id);
CREATE INDEX idx_folders_feature_id ON folders(feature_id);
CREATE INDEX idx_folders_parent_id ON folders(parent_id);

-- Document queries
CREATE INDEX idx_documents_folder_id ON documents(folder_id);
CREATE INDEX idx_documents_template_id ON documents(template_id);
CREATE INDEX idx_documents_type ON documents(type);
CREATE INDEX idx_documents_status ON documents(status);
CREATE INDEX idx_documents_created_by ON documents(created_by);
CREATE INDEX idx_documents_created_at ON documents(created_at);

-- Content queries
CREATE INDEX idx_contents_document_id ON contents(document_id);

-- Version history
CREATE INDEX idx_content_versions_content_id_created ON content_versions(content_id, created_at DESC);

-- Comments
CREATE INDEX idx_comments_document_id ON comments(document_id);
CREATE INDEX idx_comments_parent_id ON comments(parent_id);

-- Templates
CREATE INDEX idx_templates_org_id ON templates(org_id);
CREATE INDEX idx_templates_team_id ON templates(team_id);
CREATE INDEX idx_templates_type ON templates(type);
CREATE INDEX idx_template_tags_tag ON template_tags(tag);

-- Full-text search
CREATE INDEX idx_documents_search ON documents USING GIN(search_vector);
CREATE INDEX idx_contents_search ON contents USING GIN(search_vector);

-- JSONB content queries
CREATE INDEX idx_documents_metadata ON documents USING GIN(metadata);
CREATE INDEX idx_contents_data ON contents USING GIN(data);
```

### 6.2 Full-Text Search Setup

```sql
-- Trigger to auto-update search vectors on document changes
CREATE OR REPLACE FUNCTION update_document_search_vector()
RETURNS TRIGGER AS $$
BEGIN
  NEW.search_vector :=
    setweight(to_tsvector('english', COALESCE(NEW.title, '')), 'A') ||
    setweight(to_tsvector('english', COALESCE(NEW.metadata::text, '')), 'B');
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_document_search_vector
  BEFORE INSERT OR UPDATE ON documents
  FOR EACH ROW EXECUTE FUNCTION update_document_search_vector();

-- Trigger for content search vectors
CREATE OR REPLACE FUNCTION update_content_search_vector()
RETURNS TRIGGER AS $$
BEGIN
  NEW.search_vector :=
    to_tsvector('english', COALESCE(
      CASE
        WHEN NEW.content_type = 'richtext' THEN NEW.data::text
        WHEN NEW.content_type = 'table' THEN NEW.data::text
        WHEN NEW.content_type = 'code' THEN NEW.data->>'code'
        WHEN NEW.content_type = 'diagram' THEN NEW.data->>'source'
        ELSE ''
      END, ''
    ));
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_content_search_vector
  BEFORE INSERT OR UPDATE ON contents
  FOR EACH ROW EXECUTE FUNCTION update_content_search_vector();
```

---

## 7. Seed Data

The system should be seeded with:

1. **Default Organization** — "AgentDocs Org"
2. **Agent User** — "Kiro" with `isAgent: true` and a pre-configured API key
3. **Sample Templates** — One of each type (Design Doc, Feature Breakdown, Feature Mockup)
4. **Sample Team** — "Demo Team" with a sample feature and documents

This enables immediate use after deployment.
