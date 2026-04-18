# 09 — Search and Retrieval

## 1. Overview

Search and retrieval is the core value proposition for agents. While humans navigate visually through the sidebar, agents need programmatic access to find, filter, and retrieve documents efficiently. AgentDocs provides three retrieval mechanisms:

1. **Full-text search** — Find documents by content across all types
2. **Metadata queries** — Filter documents by type, status, team, feature, custom metadata
3. **Hierarchical navigation** — Traverse org → team → feature → folder → document

---

## 2. Full-Text Search

### 2.1 Implementation

Full-text search uses PostgreSQL's built-in `tsvector`/`tsquery` with weighted ranking.

**Search targets:**
| Source | Weight | Description |
|--------|--------|-------------|
| Document title | A (highest) | Title matches rank highest |
| Document metadata | B | Sprint, story ID, tags in metadata |
| Content data | C | Actual document content (rich text, table cells, code, diagram source) |

### 2.2 Search Vector Updates

Search vectors are maintained via database triggers (defined in 04-data-model.md):

- `documents.search_vector` — Updated on INSERT/UPDATE of title and metadata
- `contents.search_vector` — Updated on INSERT/UPDATE of content data

The search query joins both vectors to search across document metadata and content simultaneously.

### 2.3 Search Query

```sql
-- Simplified search query
SELECT
  d.id,
  d.title,
  d.type,
  d.status,
  ts_rank(d.search_vector, query) * 2 + ts_rank(c.search_vector, query) AS score,
  ts_headline('english', d.title, query) AS title_highlight,
  ts_headline('english', c.data::text, query, 'MaxWords=30, MinWords=15') AS content_highlight
FROM documents d
LEFT JOIN contents c ON c.document_id = d.id
CROSS JOIN plainto_tsquery('english', 'payment gateway authentication') AS query
WHERE
  d.search_vector @@ query
  OR c.search_vector @@ query
ORDER BY score DESC
LIMIT 20 OFFSET 0;
```

### 2.4 GraphQL Search API

```graphql
query {
  search(input: {
    query: "payment gateway authentication"
    type: doc                    # optional: filter by document type
    status: approved             # optional: filter by status
    teamId: "team-payments"      # optional: filter by team
    featureId: "feat-checkout"   # optional: filter by feature
    limit: 20
    offset: 0
  }) {
    items {
      document {
        id
        title
        type
        status
        folder {
          name
          feature {
            name
            team {
              name
            }
          }
        }
        updatedAt
      }
      highlights {
        field       # "title" or "content"
        snippet     # highlighted text with <mark> tags
      }
      score
    }
    total
    hasMore
  }
}
```

### 2.5 Search Features

| Feature | Implementation |
|---------|---------------|
| **Phrase search** | `"exact phrase"` → `phraseto_tsquery()` |
| **AND/OR** | Default is AND (all terms must match). OR supported via `\|` |
| **Prefix matching** | `pay*` → matches "payment", "payroll", etc. via `:*` operator |
| **Stemming** | English dictionary — "running" matches "run", "authentication" matches "authenticate" |
| **Ranking** | Title matches weighted 2x higher than content matches |
| **Highlighting** | `ts_headline()` returns snippets with matched terms highlighted |

### 2.6 Search UX (Frontend)

```
┌─────────────────────────────────────────────────────────────┐
│  🔍 payment gateway authentication                    [Search] │
├─────────────────────────────────────────────────────────────┤
│  Filters: Type [All ▼]  Status [All ▼]  Team [All ▼]       │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  📄 Payment Gateway - Technical Design          Score: 0.92  │
│     Payments Team > Checkout Feature                          │
│     Status: Approved  │  Updated: 2 days ago                  │
│     "...the <mark>payment gateway authentication</mark>       │
│      flow uses OAuth2 with the provider's API..."             │
│                                                               │
│  📊 Checkout Feature - Breakdown                 Score: 0.78  │
│     Payments Team > Checkout Feature                          │
│     Status: Draft  │  Updated: 1 week ago                     │
│     "...<mark>payment</mark> integration task includes        │
│      <mark>gateway</mark> setup and <mark>auth</mark>..."    │
│                                                               │
│  📄 Security Review - Payment Processing         Score: 0.65  │
│     Payments Team > Payment Processing Feature                │
│     Status: In Review  │  Updated: 3 days ago                 │
│     "...<mark>authentication</mark> with the                  │
│      <mark>payment gateway</mark> must use mTLS..."           │
│                                                               │
│  Showing 1-3 of 12 results                    [Load More]     │
└─────────────────────────────────────────────────────────────┘
```

---

## 3. Metadata Queries

### 3.1 Document Filtering

Agents frequently need to find documents by metadata rather than content:

```graphql
query {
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
      creator { name }
      commentCount
      updatedAt
    }
    total
    hasMore
  }
}
```

### 3.2 Supported Filters

| Filter | Type | Description |
|--------|------|-------------|
| `type` | enum | Document type: doc, sheet, slides |
| `status` | enum | Document status: draft, in_review, approved, archived |
| `createdBy` | ID | Filter by creator (useful for "my documents") |
| `featureId` | ID | All documents in a feature (across all folders) |
| `teamId` | ID | All documents in a team (across all features) |
| `templateId` | ID | All documents created from a specific template |
| `metadata` | JSON | JSONB containment query — filter by any metadata field |

### 3.3 Metadata JSONB Queries

The `metadata` filter uses PostgreSQL's `@>` (contains) operator:

```sql
-- Find documents where metadata contains { sprint: "Sprint 24" }
SELECT * FROM documents
WHERE metadata @> '{"sprint": "Sprint 24"}'::jsonb;

-- Find documents where metadata contains { sprint: "Sprint 24", priority: "high" }
SELECT * FROM documents
WHERE metadata @> '{"sprint": "Sprint 24", "priority": "high"}'::jsonb;
```

This allows agents to store and query arbitrary metadata without schema changes.

### 3.4 Sorting

| Sort Field | Description |
|-----------|-------------|
| `title` | Alphabetical by title |
| `createdAt` | By creation date |
| `updatedAt` | By last modification date |
| `status` | By status (draft → in_review → approved → archived) |

### 3.5 Pagination

All list queries use offset-based pagination:

```graphql
pagination: { limit: 20, offset: 0 }   # Page 1
pagination: { limit: 20, offset: 20 }  # Page 2
```

Response includes `total` count and `hasMore` boolean for UI pagination controls.

---

## 4. Hierarchical Navigation

### 4.1 Top-Down Traversal

Agents can navigate the hierarchy to find documents:

```graphql
# Get all teams
query { teams(orgId: "org-1") { id, name } }

# Get features for a team
query { features(teamId: "team-auth") { id, name, status } }

# Get folder tree for a feature
query {
  feature(id: "feat-login") {
    folders {
      id
      name
      children {
        id
        name
      }
      documents {
        id
        title
        type
        status
      }
    }
  }
}
```

### 4.2 Feature Context Query (Agent Power Query)

The most common agent query — get everything about a feature in one request:

```graphql
query GetFeatureContext {
  feature(id: "feat-login") {
    name
    description
    status
    team { name }
    folders {
      name
      documents {
        id
        title
        type
        status
        creator { name, isAgent }
        commentCount
        updatedAt
        links { title, url, linkType }
      }
    }
  }
}
```

This returns the complete documentation landscape for a feature in a single round trip.

### 4.3 Document with Full Content (Agent Deep Read)

When an agent needs to fully understand a document:

```graphql
query GetFullDocument {
  document(id: "doc-123") {
    title
    type
    status
    metadata
    template { name, schema }
    creator { name }
    contents {
      sectionKey
      contentType
      data
      updatedAt
    }
    comments {
      body
      author { name }
      resolved
      replies {
        body
        author { name }
      }
    }
    links { title, url, linkType }
  }
}
```

---

## 5. Agent Retrieval Patterns

### 5.1 Common Agent Queries

| Agent Need | Query Pattern |
|-----------|---------------|
| "What's the spec for this feature?" | `documents(filter: { featureId, templateId: spec-template })` |
| "What design docs need review?" | `documents(filter: { teamId, type: doc, status: in_review })` |
| "What changed since yesterday?" | `documents(filter: { teamId }, sort: { updatedAt, desc })` |
| "What are the requirements?" | `content(documentId, sectionKey: "requirements")` |
| "Find everything about payments" | `search(query: "payments")` |
| "What tasks are pending?" | `search(query: "status pending", type: sheet)` |
| "Get the breakdown for login" | `documents(filter: { featureId: login, type: sheet })` |
| "What comments need addressing?" | `comments(documentId, resolved: false)` |

### 5.2 Efficient Retrieval Tips for Agents

1. **Use section-level reads** — Don't fetch the full document if you only need one section
2. **Use metadata filters** — Narrow results before searching content
3. **Use the feature context query** — Get the full picture in one request
4. **Check `updatedAt`** — Skip re-reading documents that haven't changed
5. **Use `commentCount`** — Quickly check if there's feedback without loading comments

---

## 6. Search Indexing Strategy

### 6.1 What Gets Indexed

| Content Type | Indexed Text |
|-------------|-------------|
| `richtext` | All text content extracted from ProseMirror JSON nodes |
| `table` | All cell values concatenated |
| `code` | Code content + filename + caption |
| `diagram` | Mermaid source text + caption |
| `slide` | Title + all text content in the slide |

### 6.2 Index Maintenance

- Indexes are updated via PostgreSQL triggers on INSERT/UPDATE
- No manual reindexing needed
- For bulk imports, triggers fire automatically

### 6.3 Future: Elasticsearch Migration

If search performance degrades beyond 10,000+ documents or more advanced search features are needed (fuzzy matching, faceted search, semantic search), the search layer can be migrated to Elasticsearch:

1. Add Elasticsearch container to docker-compose
2. Create a SearchService that writes to both PostgreSQL (for triggers) and Elasticsearch (for search)
3. Swap the search query implementation — API remains unchanged
4. Frontend and agent queries remain identical

This migration is transparent to all clients because the GraphQL schema doesn't change.
