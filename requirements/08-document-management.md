# 08 — Document Management

## 1. Overview

Document management covers the full lifecycle of documents in AgentDocs: creation, reading, updating, deleting, locking, versioning, and commenting. This document specifies the behavior for each operation, including how agents and humans interact with documents differently.

---

## 2. Document Creation

### 2.1 From Template (Recommended)

The primary way to create documents — ensures consistency and structure.

**Agent flow:**
```
1. Fetch template: GET templates(name: "Design Document")
2. Create document with sections:
   POST createDocument(
     folderId, templateId, title, type,
     metadata: { sprint: "24", story: "AUTH-123" },
     sections: [
       { sectionKey: "overview", contentType: "richtext", data: {...} },
       { sectionKey: "risks", contentType: "table", data: {...} }
     ]
   )
3. System creates Document + Content records + initial ContentVersion for each section
4. Document status defaults to "draft"
```

**Human flow:**
```
1. Click "New Document" in a folder
2. Template picker modal opens — browse/search templates
3. Select template → document created with empty sections
4. Fill in sections using the editor
5. Save
```

### 2.2 Without Template (Freeform)

Documents can be created without a template for ad-hoc content.

```graphql
createDocument(input: {
  folderId: "folder-1"
  title: "Meeting Notes - Sprint 24 Planning"
  type: doc
  sections: [
    { sectionKey: "notes", contentType: "richtext", data: {...} }
  ]
})
```

No template validation is applied. The agent/user defines sections freely.

### 2.3 Partial Creation

Agents can create documents with only some sections filled. Missing required sections (per template) generate warnings but don't block creation. Sections can be added later via `addContent`.

---

## 3. Document Reading

### 3.1 Full Document Read

```graphql
query {
  document(id: "doc-123") {
    id
    title
    type
    status
    metadata
    creator { name }
    contents {
      sectionKey
      contentType
      data
      order
    }
    commentCount
    lock { lockedBy, expiresAt, user { name } }
    links { title, url, linkType }
  }
}
```

### 3.2 Section-Level Read (Agent Optimization)

Agents often need only one section, not the entire document:

```graphql
query {
  content(documentId: "doc-123", sectionKey: "requirements") {
    data
    updatedAt
  }
}
```

This avoids loading the entire document when the agent only needs specific information.

### 3.3 Metadata-Only Read

For listing and filtering, agents can request just metadata:

```graphql
query {
  documents(filter: { featureId: "feat-1", type: doc }) {
    items {
      id
      title
      status
      updatedAt
    }
    total
  }
}
```

---

## 4. Document Updating

### 4.1 Document Metadata Update

Update title, status, or metadata without touching content:

```graphql
mutation {
  updateDocument(id: "doc-123", input: {
    status: in_review
    metadata: { reviewer: "tech-lead-1" }
  }) {
    id
    status
    updatedAt
  }
}
```

No lock required for metadata-only updates.

### 4.2 Content Update (Requires Lock for Humans)

**Human editing:**
```
1. User clicks "Edit" → acquireLock(documentId)
2. User edits content in TipTap/AG Grid
3. On save → updateContent(documentId, sectionKey, { data, changeNote })
4. System creates ContentVersion automatically
5. User clicks "Done" → releaseLock(documentId)
```

**Agent editing:**
Agents bypass locking — they write directly. If a human has the document locked, the agent update is rejected with a `DOCUMENT_LOCKED` error.

```graphql
mutation {
  updateContent(
    documentId: "doc-123"
    sectionKey: "api_changes"
    input: {
      data: { columns: [...], rows: [...] }
      changeNote: "Added logout endpoint"
    }
  ) {
    id
    data
    updatedAt
  }
}
```

### 4.3 Adding New Sections

```graphql
mutation {
  addContent(documentId: "doc-123", input: {
    sectionKey: "rollback_plan"
    contentType: richtext
    data: { type: "doc", content: [...] }
    order: 10
  }) {
    id
    sectionKey
  }
}
```

### 4.4 Deleting Sections

```graphql
mutation {
  deleteContent(documentId: "doc-123", sectionKey: "rollback_plan")
}
```

---

## 5. Document Deletion

Soft delete is not implemented in the first iteration. Deletion is permanent.

```graphql
mutation {
  deleteDocument(id: "doc-123")
}
```

Cascade behavior:
- All Content records deleted
- All ContentVersion records deleted
- All Comments deleted
- DocumentLock released
- ExternalLinks deleted

A confirmation dialog is shown in the frontend before deletion.

---

## 6. Document Locking

### 6.1 Lock Model

| Field | Type | Description |
|-------|------|-------------|
| `documentId` | UUID | The locked document (unique — one lock per document) |
| `lockedBy` | UUID | User who holds the lock |
| `lockedAt` | DateTime | When the lock was acquired |
| `expiresAt` | DateTime | Auto-expiry time (lockedAt + 30 minutes) |

### 6.2 Acquiring a Lock

```graphql
mutation {
  acquireLock(documentId: "doc-123") {
    id
    lockedBy
    expiresAt
    user { name }
  }
}
```

**Rules:**
- If document is unlocked → lock is granted, expiry set to now + 30 minutes
- If document is locked by the same user → lock is renewed (expiry reset)
- If document is locked by another user and lock has NOT expired → error `DOCUMENT_LOCKED`
- If document is locked by another user and lock HAS expired → old lock is released, new lock granted

### 6.3 Releasing a Lock

```graphql
mutation {
  releaseLock(documentId: "doc-123")
}
```

Only the lock holder can release their own lock.

### 6.4 Force Release

For admin/emergency situations:

```graphql
mutation {
  forceReleaseLock(documentId: "doc-123")
}
```

Any user can force-release (no RBAC in first iteration). A future enhancement would restrict this to team leads.

### 6.5 Lock Renewal

The frontend auto-renews the lock on every save operation. If the user is actively editing, the lock won't expire.

### 6.6 Expired Lock Cleanup

A background job (or lazy cleanup on next access) removes expired locks:

```sql
DELETE FROM document_locks WHERE expires_at < NOW();
```

---

## 7. Version History

### 7.1 How Versions Are Created

Every call to `updateContent` creates a new `ContentVersion` record:

```
ContentVersion {
  id: uuid
  contentId: references Content
  data: snapshot of Content.data BEFORE the update
  changedBy: user who made the change
  changeNote: optional description of what changed
  createdAt: timestamp
}
```

The current content is always in `Content.data`. Versions store previous states.

### 7.2 Viewing Version History

```graphql
query {
  contentVersions(contentId: "content-123", pagination: { limit: 20 }) {
    id
    changedBy
    changeNote
    author { name, isAgent }
    createdAt
  }
}
```

Frontend displays:
```
Version History — Overview Section
─────────────────────────────────────────
v5  Kiro (Agent)    "Added Google login requirement"     2 hours ago
v4  Ravi            "Clarified password requirements"    5 hours ago
v3  Kiro (Agent)    "Initial content"                    1 day ago
v2  Kiro (Agent)    "Added acceptance criteria"          1 day ago
v1  Kiro (Agent)    "Created section"                    1 day ago
```

### 7.3 Viewing a Specific Version

```graphql
query {
  contentVersions(contentId: "content-123") {
    id
    data  # full content snapshot at that version
    createdAt
  }
}
```

The frontend renders the version's `data` in read-only mode using the same renderer as the current content.

### 7.4 Restoring a Version

```graphql
mutation {
  restoreContentVersion(versionId: "version-3") {
    id
    data
    updatedAt
  }
}
```

This:
1. Creates a new version from the current content (so current state is preserved in history)
2. Replaces `Content.data` with the restored version's data
3. Returns the updated content

### 7.5 Version Retention

All versions are retained indefinitely in the first iteration. A future enhancement could add retention policies (e.g., keep last 50 versions, or versions from the last 90 days).

---

## 8. Comments

### 8.1 Comment Model

Comments are document-level (not inline/anchored) in the first iteration. They appear in a dedicated "Comments" tab on the document page.

| Field | Type | Description |
|-------|------|-------------|
| `documentId` | UUID | The document being commented on |
| `parentId` | UUID (nullable) | Parent comment for threaded replies |
| `authorId` | UUID | Who wrote the comment |
| `body` | String | Comment text (plain text, supports markdown) |
| `resolved` | Boolean | Whether the comment has been resolved |

### 8.2 Creating a Comment

```graphql
mutation {
  createComment(input: {
    documentId: "doc-123"
    body: "The API changes section is missing the rate limiting endpoint. Please add it."
  }) {
    id
    body
    author { name }
    createdAt
  }
}
```

### 8.3 Replying to a Comment

```graphql
mutation {
  createComment(input: {
    documentId: "doc-123"
    parentId: "comment-1"
    body: "Good catch, I'll add it in the next revision."
  }) {
    id
    body
    parentId
  }
}
```

### 8.4 Resolving a Comment

```graphql
mutation {
  resolveComment(id: "comment-1") {
    id
    resolved
  }
}
```

Resolved comments are visually dimmed in the UI but still visible. They can be filtered out.

### 8.5 Comment Display

```
Comments (3 open, 2 resolved)
─────────────────────────────────────────
┌─ Priya (Tech Lead) — 2 hours ago ──────────────────┐
│ The API changes section is missing the rate         │
│ limiting endpoint. Please add it.                   │
│                                                      │
│   ┌─ Kiro (Agent) — 1 hour ago ──────────────────┐ │
│   │ Added rate limiting endpoint to API changes    │ │
│   │ section. See v5 of the document.               │ │
│   └────────────────────────────────────────────────┘ │
│                                                      │
│ [Resolve]  [Reply]                                   │
└──────────────────────────────────────────────────────┘

┌─ Ravi — 3 hours ago ────────────────────────────────┐
│ Should we add a rollback plan section?               │
│                                                      │
│ [Resolve]  [Reply]                                   │
└──────────────────────────────────────────────────────┘

── Resolved ──────────────────────────────────────────
┌─ Priya — 1 day ago ─────────────────── ✅ Resolved ─┐
│ Typo in the overview section.                        │
└──────────────────────────────────────────────────────┘
```

### 8.6 Agent Comments

Agents can also create comments (e.g., to flag issues or ask questions):

```graphql
mutation {
  createComment(input: {
    documentId: "doc-123"
    body: "Note: The user service dependency is not listed in the dependencies section. I've added it based on the codebase analysis."
  }) {
    id
  }
}
```

---

## 9. External Links

### 9.1 Adding Links

Documents can have external links to Jira tickets, GitHub PRs, Figma designs, etc.

```graphql
mutation {
  createExternalLink(input: {
    documentId: "doc-123"
    title: "AUTH-123"
    url: "https://jira.example.com/browse/AUTH-123"
    linkType: jira
  }) {
    id
    title
    url
  }
}
```

### 9.2 Display

External links appear in the document header as clickable badges:

```
📄 Login API - Technical Design
Status: In Review  │  🔗 AUTH-123 (Jira)  │  🔗 PR #456 (GitHub)
```

### 9.3 Supported Link Types

| Type | Icon | Description |
|------|------|-------------|
| `jira` | 🎫 | Jira ticket |
| `github` | 🐙 | GitHub PR or issue |
| `figma` | 🎨 | Figma design file |
| `confluence` | 📘 | Confluence page |
| `other` | 🔗 | Any other URL |

---

## 10. Document Status Workflow

### 10.1 Default Statuses

| Status | Description | Who Typically Sets It |
|--------|-------------|----------------------|
| `draft` | Initial state, being written | Agent or author |
| `in_review` | Ready for review | Author |
| `approved` | Review passed | Reviewer |
| `archived` | No longer active | Anyone |

### 10.2 Transitions

Any status can transition to any other status (no enforced workflow in the first iteration). The frontend provides a dropdown to change status.

```
draft ──→ in_review ──→ approved ──→ archived
  ↑           │             │
  └───────────┘             │
  └─────────────────────────┘
```

### 10.3 Status in the UI

Status is displayed as a colored badge:
- `draft` — Gray
- `in_review` — Yellow
- `approved` — Green
- `archived` — Red/dimmed
