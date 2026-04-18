# 05 — API Design

## 1. Overview

AgentDocs exposes a single GraphQL API at `POST /graphql` that serves both the web frontend and AI agents. The API uses code-first schema generation via NestJS `@nestjs/graphql` with Apollo Server.

Two additional REST endpoints exist for non-GraphQL concerns:
- `GET /health` — Health check
- `POST /auth/login` — JWT token exchange (returns token for GraphQL auth)

---

## 2. Authentication

### 2.1 Human Users

```
POST /auth/login
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "..."
}

Response:
{
  "accessToken": "eyJhbGciOiJIUzI1NiIs...",
  "user": { "id": "...", "name": "...", "email": "..." }
}
```

Subsequent GraphQL requests include:
```
Authorization: Bearer <accessToken>
```

### 2.2 Agent (Kiro)

Agents authenticate via API key in a custom header:
```
X-API-Key: <agent-api-key>
```

The API key maps to the Kiro agent user. All mutations are attributed to this user.

### 2.3 Auth Guard Logic

```
1. Check for X-API-Key header → if valid, authenticate as agent user
2. Check for Authorization: Bearer <token> → if valid, authenticate as human user
3. If neither, return 401 Unauthorized
```

---

## 3. GraphQL Schema

### 3.1 Enums

```graphql
enum DocumentType {
  doc
  sheet
  slides
}

enum DocumentStatus {
  draft
  in_review
  approved
  archived
}

enum ContentType {
  richtext
  table
  diagram
  code
  slide
}

enum FeatureStatus {
  active
  completed
  archived
}

enum LinkType {
  jira
  github
  figma
  confluence
  other
}

enum SortDirection {
  asc
  desc
}
```

### 3.2 Types

```graphql
type Organization {
  id: ID!
  name: String!
  description: String
  settings: JSON
  teams: [Team!]!
  templates: [Template!]!
  createdAt: DateTime!
  updatedAt: DateTime!
}

type Team {
  id: ID!
  orgId: ID!
  name: String!
  description: String
  org: Organization!
  features: [Feature!]!
  members: [TeamMember!]!
  createdAt: DateTime!
  updatedAt: DateTime!
}

type TeamMember {
  id: ID!
  teamId: ID!
  userId: ID!
  role: String!
  team: Team!
  user: User!
}

type Feature {
  id: ID!
  teamId: ID!
  name: String!
  description: String
  status: FeatureStatus!
  team: Team!
  folders: [Folder!]!
  documentCount: Int!
  createdAt: DateTime!
  updatedAt: DateTime!
}

type Folder {
  id: ID!
  featureId: ID!
  parentId: ID
  name: String!
  order: Int!
  feature: Feature!
  parent: Folder
  children: [Folder!]!
  documents: [Document!]!
  createdAt: DateTime!
  updatedAt: DateTime!
}

type Document {
  id: ID!
  folderId: ID!
  templateId: ID
  title: String!
  type: DocumentType!
  status: DocumentStatus!
  metadata: JSON
  createdBy: ID!
  folder: Folder!
  template: Template
  creator: User!
  contents: [Content!]!
  comments: [Comment!]!
  commentCount: Int!
  lock: DocumentLock
  links: [ExternalLink!]!
  versionCount: Int!
  createdAt: DateTime!
  updatedAt: DateTime!
}

type Content {
  id: ID!
  documentId: ID!
  sectionKey: String!
  contentType: ContentType!
  data: JSON!
  order: Int!
  document: Document!
  versions: [ContentVersion!]!
  createdAt: DateTime!
  updatedAt: DateTime!
}

type ContentVersion {
  id: ID!
  contentId: ID!
  data: JSON!
  changedBy: ID!
  changeNote: String
  author: User!
  createdAt: DateTime!
}

type Comment {
  id: ID!
  documentId: ID!
  parentId: ID
  authorId: ID!
  body: String!
  resolved: Boolean!
  author: User!
  replies: [Comment!]!
  createdAt: DateTime!
  updatedAt: DateTime!
}

type DocumentLock {
  id: ID!
  documentId: ID!
  lockedBy: ID!
  user: User!
  lockedAt: DateTime!
  expiresAt: DateTime!
}

type ExternalLink {
  id: ID!
  documentId: ID!
  title: String!
  url: String!
  linkType: LinkType!
  createdAt: DateTime!
}

type Template {
  id: ID!
  orgId: ID!
  teamId: ID
  name: String!
  description: String
  type: DocumentType!
  schema: JSON!
  tags: [String!]!
  createdBy: ID!
  creator: User!
  createdAt: DateTime!
  updatedAt: DateTime!
}

type User {
  id: ID!
  email: String!
  name: String!
  isAgent: Boolean!
  createdAt: DateTime!
}

# Search result type
type SearchResult {
  document: Document!
  highlights: [SearchHighlight!]!
  score: Float!
}

type SearchHighlight {
  field: String!
  snippet: String!
}

# Pagination
type PaginatedDocuments {
  items: [Document!]!
  total: Int!
  hasMore: Boolean!
}

type PaginatedComments {
  items: [Comment!]!
  total: Int!
  hasMore: Boolean!
}

type PaginatedSearchResults {
  items: [SearchResult!]!
  total: Int!
  hasMore: Boolean!
}
```

### 3.3 Inputs

```graphql
# Organization
input CreateOrganizationInput {
  name: String!
  description: String
}

input UpdateOrganizationInput {
  name: String
  description: String
  settings: JSON
}

# Team
input CreateTeamInput {
  orgId: ID!
  name: String!
  description: String
}

input UpdateTeamInput {
  name: String
  description: String
}

input AddTeamMemberInput {
  teamId: ID!
  userId: ID!
  role: String
}

# Feature
input CreateFeatureInput {
  teamId: ID!
  name: String!
  description: String
}

input UpdateFeatureInput {
  name: String
  description: String
  status: FeatureStatus
}

# Folder
input CreateFolderInput {
  featureId: ID!
  parentId: ID
  name: String!
  order: Int
}

input UpdateFolderInput {
  name: String
  order: Int
  parentId: ID
}

# Document
input CreateDocumentInput {
  folderId: ID!
  templateId: ID
  title: String!
  type: DocumentType!
  status: DocumentStatus
  metadata: JSON
  sections: [CreateContentInput!]
}

input UpdateDocumentInput {
  title: String
  status: DocumentStatus
  metadata: JSON
}

# Content
input CreateContentInput {
  sectionKey: String!
  contentType: ContentType!
  data: JSON!
  order: Int
}

input UpdateContentInput {
  data: JSON!
  changeNote: String
}

# Comment
input CreateCommentInput {
  documentId: ID!
  parentId: ID
  body: String!
}

input UpdateCommentInput {
  body: String
  resolved: Boolean
}

# External Link
input CreateExternalLinkInput {
  documentId: ID!
  title: String!
  url: String!
  linkType: LinkType!
}

# Template
input CreateTemplateInput {
  orgId: ID!
  teamId: ID
  name: String!
  description: String
  type: DocumentType!
  schema: JSON!
  tags: [String!]
}

input UpdateTemplateInput {
  name: String
  description: String
  schema: JSON
  tags: [String!]
}

# Search & Filtering
input DocumentFilterInput {
  type: DocumentType
  status: DocumentStatus
  createdBy: ID
  featureId: ID
  teamId: ID
  templateId: ID
  metadata: JSON
}

input SearchInput {
  query: String!
  type: DocumentType
  status: DocumentStatus
  teamId: ID
  featureId: ID
  limit: Int = 20
  offset: Int = 0
}

input PaginationInput {
  limit: Int = 20
  offset: Int = 0
}

input DocumentSortInput {
  field: String! # "title", "createdAt", "updatedAt", "status"
  direction: SortDirection!
}

# User
input CreateUserInput {
  orgId: ID!
  email: String!
  name: String!
  password: String!
}
```

### 3.4 Queries

```graphql
type Query {
  # Organization
  organization(id: ID!): Organization
  organizations: [Organization!]!

  # Team
  team(id: ID!): Team
  teams(orgId: ID!): [Team!]!

  # Feature
  feature(id: ID!): Feature
  features(teamId: ID!, status: FeatureStatus): [Feature!]!

  # Folder
  folder(id: ID!): Folder
  folders(featureId: ID!, parentId: ID): [Folder!]!

  # Document
  document(id: ID!): Document
  documents(
    folderId: ID
    filter: DocumentFilterInput
    sort: DocumentSortInput
    pagination: PaginationInput
  ): PaginatedDocuments!

  # Content — allows fetching a specific section
  content(documentId: ID!, sectionKey: String!): Content
  contentVersions(contentId: ID!, pagination: PaginationInput): [ContentVersion!]!

  # Comments
  comments(documentId: ID!, pagination: PaginationInput): PaginatedComments!

  # Template
  template(id: ID!): Template
  templates(
    orgId: ID!
    teamId: ID
    type: DocumentType
    tags: [String!]
    name: String
  ): [Template!]!

  # Search
  search(input: SearchInput!): PaginatedSearchResults!

  # User
  me: User!
  users(orgId: ID!): [User!]!
}
```

### 3.5 Mutations

```graphql
type Mutation {
  # Organization
  createOrganization(input: CreateOrganizationInput!): Organization!
  updateOrganization(id: ID!, input: UpdateOrganizationInput!): Organization!

  # Team
  createTeam(input: CreateTeamInput!): Team!
  updateTeam(id: ID!, input: UpdateTeamInput!): Team!
  deleteTeam(id: ID!): Boolean!
  addTeamMember(input: AddTeamMemberInput!): TeamMember!
  removeTeamMember(teamId: ID!, userId: ID!): Boolean!

  # Feature
  createFeature(input: CreateFeatureInput!): Feature!
  updateFeature(id: ID!, input: UpdateFeatureInput!): Feature!
  deleteFeature(id: ID!): Boolean!

  # Folder
  createFolder(input: CreateFolderInput!): Folder!
  updateFolder(id: ID!, input: UpdateFolderInput!): Folder!
  deleteFolder(id: ID!): Boolean!

  # Document
  createDocument(input: CreateDocumentInput!): Document!
  updateDocument(id: ID!, input: UpdateDocumentInput!): Document!
  deleteDocument(id: ID!): Boolean!

  # Content (section-level updates)
  updateContent(
    documentId: ID!
    sectionKey: String!
    input: UpdateContentInput!
  ): Content!
  addContent(documentId: ID!, input: CreateContentInput!): Content!
  deleteContent(documentId: ID!, sectionKey: String!): Boolean!
  restoreContentVersion(versionId: ID!): Content!

  # Document Locking
  acquireLock(documentId: ID!): DocumentLock!
  releaseLock(documentId: ID!): Boolean!
  forceReleaseLock(documentId: ID!): Boolean! # admin override

  # Comments
  createComment(input: CreateCommentInput!): Comment!
  updateComment(id: ID!, input: UpdateCommentInput!): Comment!
  deleteComment(id: ID!): Boolean!
  resolveComment(id: ID!): Comment!

  # External Links
  createExternalLink(input: CreateExternalLinkInput!): ExternalLink!
  deleteExternalLink(id: ID!): Boolean!

  # Templates
  createTemplate(input: CreateTemplateInput!): Template!
  updateTemplate(id: ID!, input: UpdateTemplateInput!): Template!
  deleteTemplate(id: ID!): Boolean!

  # User
  createUser(input: CreateUserInput!): User!
}
```

---

## 4. Agent-Specific API Patterns

### 4.1 Agent Creates a Document from Template

```graphql
# Step 1: Fetch template
query GetTemplate {
  templates(orgId: "org-1", name: "Design Document", type: doc) {
    id
    name
    schema
  }
}

# Step 2: Create document with all sections
mutation CreateDesignDoc {
  createDocument(input: {
    folderId: "folder-design-docs"
    templateId: "template-design-doc"
    title: "Login API - Technical Design"
    type: doc
    metadata: { sprint: "Sprint 24", story: "AUTH-123" }
    sections: [
      {
        sectionKey: "overview"
        contentType: richtext
        data: {
          type: "doc",
          content: [
            { type: "paragraph", content: [{ type: "text", text: "This document describes the technical design for the Login API feature." }] }
          ]
        }
        order: 0
      },
      {
        sectionKey: "api_changes"
        contentType: table
        data: {
          columns: [
            { key: "endpoint", title: "Endpoint", type: "text" },
            { key: "method", title: "Method", type: "text" },
            { key: "change", title: "Change", type: "text" }
          ],
          rows: [
            { id: "r1", endpoint: "/auth/login", method: "POST", change: "New endpoint" },
            { id: "r2", endpoint: "/auth/refresh", method: "POST", change: "New endpoint" }
          ]
        }
        order: 1
      },
      {
        sectionKey: "risks"
        contentType: table
        data: {
          columns: [
            { key: "risk", title: "Risk", type: "text" },
            { key: "severity", title: "Severity", type: "text" },
            { key: "mitigation", title: "Mitigation", type: "text" }
          ],
          rows: [
            { id: "r1", risk: "Brute force attacks", severity: "High", mitigation: "Rate limiting + account lockout" }
          ]
        }
        order: 2
      }
    ]
  }) {
    id
    title
    status
    contents {
      sectionKey
      contentType
    }
  }
}
```

### 4.2 Agent Reads a Specific Section

```graphql
query GetRequirements {
  content(documentId: "doc-123", sectionKey: "requirements") {
    sectionKey
    contentType
    data
    updatedAt
  }
}
```

### 4.3 Agent Updates a Section

```graphql
mutation UpdateApiChanges {
  updateContent(
    documentId: "doc-123"
    sectionKey: "api_changes"
    input: {
      data: {
        columns: [
          { key: "endpoint", title: "Endpoint", type: "text" },
          { key: "method", title: "Method", type: "text" },
          { key: "change", title: "Change", type: "text" }
        ],
        rows: [
          { id: "r1", endpoint: "/auth/login", method: "POST", change: "New endpoint" },
          { id: "r2", endpoint: "/auth/refresh", method: "POST", change: "New endpoint" },
          { id: "r3", endpoint: "/auth/logout", method: "POST", change: "New endpoint" }
        ]
      }
      changeNote: "Added logout endpoint"
    }
  ) {
    id
    data
    updatedAt
  }
}
```

### 4.4 Agent Searches Across Documents

```graphql
query SearchPaymentDocs {
  search(input: {
    query: "payment gateway authentication"
    type: doc
    teamId: "team-payments"
    limit: 10
  }) {
    items {
      document {
        id
        title
        type
        status
        folder {
          feature {
            name
          }
        }
      }
      highlights {
        field
        snippet
      }
      score
    }
    total
    hasMore
  }
}
```

### 4.5 Agent Queries Documents by Metadata

```graphql
query GetSprintDesignDocs {
  documents(
    filter: {
      type: doc
      status: in_review
      teamId: "team-auth"
      metadata: { sprint: "Sprint 24" }
    }
    sort: { field: "updatedAt", direction: desc }
    pagination: { limit: 10, offset: 0 }
  ) {
    items {
      id
      title
      status
      metadata
      creator {
        name
      }
      commentCount
      updatedAt
    }
    total
    hasMore
  }
}
```

### 4.6 Agent Gets Full Feature Context

```graphql
query GetFeatureContext {
  feature(id: "feature-login") {
    name
    description
    status
    folders {
      name
      documents {
        id
        title
        type
        status
        updatedAt
      }
    }
  }
}
```

---

## 5. Error Handling

### 5.1 Error Format

```json
{
  "errors": [
    {
      "message": "Document is locked by another user",
      "extensions": {
        "code": "DOCUMENT_LOCKED",
        "lockedBy": "user-123",
        "expiresAt": "2026-04-18T14:30:00Z"
      }
    }
  ]
}
```

### 5.2 Error Codes

| Code | HTTP Equivalent | Description |
|------|----------------|-------------|
| `UNAUTHENTICATED` | 401 | Missing or invalid auth token/API key |
| `FORBIDDEN` | 403 | User lacks permission (future RBAC) |
| `NOT_FOUND` | 404 | Entity does not exist |
| `DOCUMENT_LOCKED` | 409 | Document is locked by another user |
| `LOCK_EXPIRED` | 409 | Lock has expired, re-acquire needed |
| `VALIDATION_ERROR` | 400 | Input validation failed |
| `TEMPLATE_MISMATCH` | 400 | Content doesn't match template schema |
| `DUPLICATE_ENTRY` | 409 | Unique constraint violation |

---

## 6. Rate Limiting & Performance

### 6.1 Rate Limits

| Client Type | Limit | Window |
|-------------|-------|--------|
| Human (JWT) | 100 requests | per minute |
| Agent (API Key) | 300 requests | per minute |

### 6.2 Query Complexity Limits

- Maximum query depth: 5 levels
- Maximum query complexity score: 1000
- Pagination enforced: max 100 items per page

### 6.3 DataLoader for N+1 Prevention

All resolvers that load related entities use DataLoader to batch database queries:

```typescript
// Example: Loading creators for a list of documents
// Without DataLoader: N queries (one per document)
// With DataLoader: 1 query (batch all user IDs)
```

Entities requiring DataLoaders:
- Document → Creator (User)
- Document → Template
- Document → Contents
- Content → Versions
- Comment → Author (User)
- Comment → Replies
