# 02 — Solution Overview

## 1. Product Vision

**AgentDocs** is an agent-native document management platform where AI agents and humans collaborate on structured content. Agents write structured data through a GraphQL API; humans view, edit, and review that same data rendered as familiar document formats (docs, spreadsheets, presentations) in a web interface.

> **Core Principle**: Structured data is the source of truth. Documents, spreadsheets, and slides are views — not the source.

---

## 2. Product Goals

### 2.1 Primary Goals

1. **Eliminate format conversion overhead** — Agents write and read structured JSON/GraphQL. No formatting, no parsing.
2. **Unified document platform** — All documentation for a feature lives in one place: specs, breakdowns, design docs, reviews, slides.
3. **Template-driven consistency** — Every document is created from a template that defines its structure. Agents fetch templates and fill in sections.
4. **Familiar human interface** — Despite structured storage, humans see and edit rich documents, spreadsheets, and presentations.
5. **Efficient agent retrieval** — Agents query by metadata, search full-text, and retrieve specific sections — not entire documents.

### 2.2 Secondary Goals

6. **Team and feature organization** — Org → Team → Feature hierarchy with folder management.
7. **Review workflow support** — Comments, document status tracking, edit locking.
8. **Version history** — Track all changes, enable rollback, support incremental reads.
9. **Self-hosted and fast** — Runs on localhost, no cloud dependencies, sub-second API responses.

---

## 3. Design Principles

### 3.1 Agent-First, Human-Friendly

Every design decision prioritizes agent efficiency while ensuring humans have a productive experience. The API is the primary interface; the web UI is a rendering layer.

### 3.2 One Write, Multiple Views

Content is stored once in a structured format. The frontend renders it as the appropriate view based on document type:
- `type: "doc"` → Rich text editor view
- `type: "sheet"` → Spreadsheet grid view
- `type: "slides"` → Presentation slide view

### 3.3 Structure Over Formatting

Store meaning, not markup. A requirement is stored as `{ type: "requirement", text: "...", priority: "high" }` — not as a bold heading followed by a bullet point. Formatting is applied at render time.

### 3.4 Templates Define Contracts

Templates are contracts between agents and the system. They define what sections a document must have, what data types each section expects, and what metadata is required. This ensures consistency and enables reliable retrieval.

### 3.5 Everything Is Queryable

Every piece of content has metadata (type, status, tags, feature, team). Agents can query by any combination of these fields. Full-text search spans all content.

### 3.6 No Built-in AI

AgentDocs has zero AI features. It is a dumb, fast, structured data store with a rendering layer. AI agents connect externally via the API. This keeps the system simple, predictable, and under the user's control.

---

## 4. Key Concepts

### 4.1 Organization Hierarchy

```
Organization
  └── Team
       └── Feature
            └── Folders (optional nesting)
                 └── Documents
```

- **Organization**: Top-level entity. One org per deployment.
- **Team**: A development team within the org (e.g., "Payments Team", "Auth Team").
- **Feature**: A feature or epic the team is working on (e.g., "Login Feature", "Payment Gateway"). Groups all related documents.
- **Folder**: Optional sub-grouping within a feature (e.g., "Design Docs", "Sprint 24 Docs").
- **Document**: A single document of any type (doc, sheet, slides).

### 4.2 Document Types

| Type | Storage Format | Rendered As | Editor |
|------|---------------|-------------|--------|
| `doc` | Structured JSON (sections with rich text blocks) | Rich text document | TipTap (editable) |
| `sheet` | JSON array of rows with typed columns | Spreadsheet grid | AG Grid (editable) |
| `slides` | JSON array of slide objects | Presentation viewer | Reveal.js (read-only) |

### 4.3 Templates

A template defines:
- **Document type** (doc, sheet, slides)
- **Sections/columns/slides** with their expected content types
- **Required vs optional sections**
- **Scope** (org-level, team-level, or tagged for discovery)
- **Tags** for categorization and search

Example template types:
- Specification Document (doc)
- Feature Breakdown (sheet)
- Design Document (doc)
- Spike Document (doc)
- Performance Analysis (doc)
- Security Review (doc)
- Implementation Plan (doc)
- Feature Mockup (slides)

### 4.4 Content Model

Each document contains **content blocks** — the atomic units of information:

- **Rich Text Block**: A section of prose (overview, description, rationale)
- **Table Block**: Structured rows and columns (API changes, risks, tasks)
- **Diagram Block**: Mermaid syntax rendered as SVG (architecture, flow)
- **Code Block**: Syntax-highlighted code snippets
- **List Block**: Ordered/unordered lists (requirements, steps)

For sheet-type documents, the entire document is a single table block with defined columns.
For slides-type documents, each slide is a content block with a layout and child elements.

### 4.5 Agent Identity

Agents operate under a single shared identity: **"Kiro"**. All agent-created or agent-modified content is attributed to this identity. Human users authenticate separately. This keeps the auth model simple while maintaining clear attribution.

---

## 5. User Personas

### 5.1 AI Agent (Kiro)

- Creates documents from templates via GraphQL API
- Reads document content for context (specs, designs, breakdowns)
- Updates documents (adds sections, modifies content)
- Searches across all documents for relevant information
- Queries by metadata (type, status, feature, team)

### 5.2 Developer

- Views documents created by agents
- Edits and refines document content
- Adds comments during review cycles
- Navigates feature folders to find related docs
- Uses the platform as the single source of truth for feature documentation

### 5.3 Tech Lead

- Reviews design documents and adds comments
- Manages templates for the team
- Views feature-level documentation status
- Creates and organizes features and folders

### 5.4 Product Owner

- Views and edits spec documents
- Reviews breakdown sheets
- Navigates by team and feature

---

## 6. Core Workflows

### 6.1 Agent Creates a Document

```
1. Agent receives task: "Create design doc for Login API story"
2. Agent calls: GET /templates?name=Design Document
3. Agent receives template structure (sections, expected content types)
4. Agent analyzes the codebase and Jira story
5. Agent calls: POST /documents with:
   - template_id
   - feature_id
   - title
   - content for each section (structured JSON)
6. Document is created with status "draft"
7. Human opens the web UI and sees a fully rendered design document
```

### 6.2 Human Reviews a Document

```
1. Human navigates to Feature → Design Docs folder
2. Opens the design document
3. Reads rendered content (rich text, tables, diagrams)
4. Switches to Comments tab
5. Adds comments on specific sections
6. Changes document status to "in_review" or "approved"
```

### 6.3 Agent Retrieves Context

```
1. Agent needs context for implementation
2. Agent calls: GET /documents?feature=login&type=spec
3. Receives structured spec content — no parsing needed
4. Agent calls: GET /documents/{id}/sections/requirements
5. Receives just the requirements section
6. Agent proceeds with implementation using structured data
```

### 6.4 Agent Updates a Document

```
1. Agent needs to add a new requirement to the spec
2. Agent calls: PATCH /documents/{id}/sections/requirements
3. Adds new item to the structured content
4. Version is automatically created
5. Human sees the update in the web UI immediately
```

### 6.5 Team Member Searches for Information

```
1. User types "payment gateway authentication" in search
2. System searches full-text across all documents
3. Results show matching documents with snippets
4. User can filter by type, team, feature, status
5. Clicks through to the relevant document
```

---

## 7. What AgentDocs Is NOT

- **Not a project management tool** — It doesn't replace Jira. It complements it by housing the documentation that Jira stories reference.
- **Not an AI platform** — It has no built-in AI. It's a data store that AI agents connect to.
- **Not a real-time collaboration tool** — It uses locking for edit conflicts, not real-time co-editing like Google Docs.
- **Not a code repository** — It stores documentation, not source code.
- **Not a communication tool** — Comments are for document review, not team chat.

---

## 8. Key Differentiators from Existing Tools

| Aspect | Google Workspace | Confluence | Notion | AgentDocs |
|--------|-----------------|------------|--------|-----------|
| Agent API | MCP (format-specific) | REST (HTML) | REST (blocks) | GraphQL (structured) |
| Data model | Files | Pages | Blocks | Typed content blocks with templates |
| Multi-format | Separate apps | Pages only | Pages + DBs | Doc + Sheet + Slides in one |
| Templates | Manual | Manual | Manual | First-class, agent-fetchable |
| Search | Per-app | Full-text | Full-text | Full-text + metadata + type filtering |
| Self-hosted | No | Server edition | No | Yes, localhost |
| Built-in AI | Yes (Gemini) | Yes (Atlassian AI) | Yes (Notion AI) | No — agents connect externally |
| Feature grouping | Folders | Spaces | Workspaces | Org → Team → Feature hierarchy |

---

## 9. Scope Boundaries

### In Scope (First Iteration)
- Org, Team, Feature, Folder hierarchy
- Document CRUD (doc, sheet, slides types)
- Template library (create, manage, fetch)
- Rich text editing for doc-type documents
- Editable spreadsheet grid for sheet-type documents
- Read-only presentation viewer for slides-type documents
- Comments tab on documents
- Document locking for edit conflicts
- Version history
- Full-text search + metadata queries
- GraphQL API for agent access
- User authentication (simple)
- Agent identity (single Kiro user)
- External links on documents/features

### Out of Scope (First Iteration)
- Inline/anchored comments (deferred — document-level comments only)
- Real-time collaborative editing
- Notifications and webhooks
- Role-based access control (all users have equal access)
- Import/export to .docx/.xlsx/.pptx
- Custom status workflows per template (nice-to-have, deferred)
- Mobile interface
- Integration with Jira/GitHub APIs (external links only)
