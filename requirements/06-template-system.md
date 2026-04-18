# 06 — Template System

## 1. Overview

The template system is the contract layer between agents and AgentDocs. Templates define the structure of documents — what sections they contain, what content types each section expects, and what metadata is required. When an agent creates a document, it fetches the template first, then fills in each section according to the template's schema.

Templates ensure:
- **Consistency** — Every design doc has the same sections, every breakdown sheet has the same columns
- **Agent reliability** — Agents know exactly what structure to produce
- **Discoverability** — Agents can search for templates by name, type, or tags
- **Flexibility** — Anyone (including agents) can create new templates

---

## 2. Template Scoping

Templates exist at three levels:

| Scope | Visibility | Use Case |
|-------|-----------|----------|
| **Org-level** | All teams in the org | Standard templates (Design Doc, Spec, Breakdown) |
| **Team-level** | Only the specific team | Team-specific templates (e.g., backend team's API Design Doc) |
| **Tagged** | Discoverable via tags | Cross-cutting templates (e.g., "security", "performance") |

### Resolution Order

When an agent searches for a template:
1. Search team-level templates first (most specific)
2. Fall back to org-level templates
3. Tags can be used to filter at any level

```graphql
# Agent looks for a Design Document template for their team
templates(orgId: "org-1", teamId: "team-backend", name: "Design Document", type: doc)

# If not found at team level, fall back to org level
templates(orgId: "org-1", name: "Design Document", type: doc)

# Or search by tags
templates(orgId: "org-1", tags: ["security", "review"])
```

---

## 3. Template Schema Definition

### 3.1 Doc Template

A doc template defines an ordered list of sections. Each section specifies:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `key` | string | Yes | Unique identifier for the section (used in API) |
| `title` | string | Yes | Display title for the section |
| `contentType` | enum | Yes | "richtext", "table", "diagram", "code" |
| `required` | boolean | Yes | Whether the section must be filled |
| `description` | string | No | Guidance for the agent/user on what to include |
| `columns` | array | Conditional | Required when contentType is "table" — defines column schema |
| `defaultContent` | JSON | No | Pre-filled content for the section |

Example — **Design Document Template**:

```json
{
  "name": "Design Document",
  "type": "doc",
  "description": "Technical design document for a user story or feature",
  "schema": {
    "sections": [
      {
        "key": "overview",
        "title": "Overview",
        "contentType": "richtext",
        "required": true,
        "description": "High-level summary of the change. What is being built and why."
      },
      {
        "key": "story_context",
        "title": "Story Context",
        "contentType": "richtext",
        "required": true,
        "description": "Link to Jira story, acceptance criteria, and relevant spec sections."
      },
      {
        "key": "technical_approach",
        "title": "Technical Approach",
        "contentType": "richtext",
        "required": true,
        "description": "Detailed technical changes — backend, frontend, database, API."
      },
      {
        "key": "api_changes",
        "title": "API Changes",
        "contentType": "table",
        "required": false,
        "description": "New or modified API endpoints.",
        "columns": [
          { "key": "endpoint", "title": "Endpoint", "type": "text" },
          { "key": "method", "title": "Method", "type": "select", "options": ["GET", "POST", "PUT", "PATCH", "DELETE"] },
          { "key": "description", "title": "Description", "type": "text" },
          { "key": "breaking", "title": "Breaking Change?", "type": "select", "options": ["Yes", "No"] }
        ]
      },
      {
        "key": "db_changes",
        "title": "Database Changes",
        "contentType": "table",
        "required": false,
        "description": "Schema changes, migrations, new tables or columns.",
        "columns": [
          { "key": "table", "title": "Table", "type": "text" },
          { "key": "change", "title": "Change", "type": "text" },
          { "key": "migration", "title": "Migration Required?", "type": "select", "options": ["Yes", "No"] }
        ]
      },
      {
        "key": "architecture_diagram",
        "title": "Architecture Diagram",
        "contentType": "diagram",
        "required": false,
        "description": "Mermaid diagram showing component interactions."
      },
      {
        "key": "dependencies",
        "title": "Dependencies",
        "contentType": "table",
        "required": true,
        "description": "External dependencies, services, or libraries required.",
        "columns": [
          { "key": "dependency", "title": "Dependency", "type": "text" },
          { "key": "type", "title": "Type", "type": "select", "options": ["Service", "Library", "API", "Database"] },
          { "key": "impact", "title": "Impact", "type": "text" }
        ]
      },
      {
        "key": "testing_strategy",
        "title": "Testing Strategy",
        "contentType": "richtext",
        "required": true,
        "description": "Unit tests, integration tests, E2E tests planned."
      },
      {
        "key": "risks",
        "title": "Risks & Mitigations",
        "contentType": "table",
        "required": true,
        "description": "Identified risks and their mitigations.",
        "columns": [
          { "key": "risk", "title": "Risk", "type": "text" },
          { "key": "severity", "title": "Severity", "type": "select", "options": ["Low", "Medium", "High", "Critical"] },
          { "key": "likelihood", "title": "Likelihood", "type": "select", "options": ["Low", "Medium", "High"] },
          { "key": "mitigation", "title": "Mitigation", "type": "text" }
        ]
      },
      {
        "key": "rollback_plan",
        "title": "Rollback Plan",
        "contentType": "richtext",
        "required": false,
        "description": "Steps to rollback if the change causes issues in production."
      }
    ]
  },
  "tags": ["design", "development", "review"]
}
```

### 3.2 Sheet Template

A sheet template defines columns for a spreadsheet-style document:

```json
{
  "name": "Feature Breakdown",
  "type": "sheet",
  "description": "User story and task breakdown for a feature",
  "schema": {
    "columns": [
      { "key": "story_id", "title": "Story ID", "type": "text", "width": 100, "frozen": true },
      { "key": "story_title", "title": "Story Title", "type": "text", "width": 250, "frozen": true },
      { "key": "task", "title": "Task", "type": "text", "width": 300 },
      { "key": "component", "title": "Component", "type": "select", "options": ["Frontend", "Backend", "Database", "DevOps", "Testing"], "width": 120 },
      { "key": "estimate", "title": "Estimate (pts)", "type": "number", "width": 120 },
      { "key": "priority", "title": "Priority", "type": "select", "options": ["P0 - Critical", "P1 - High", "P2 - Medium", "P3 - Low"], "width": 120 },
      { "key": "assignee", "title": "Assignee", "type": "text", "width": 150 },
      { "key": "status", "title": "Status", "type": "select", "options": ["Backlog", "Ready", "In Progress", "In Review", "Done"], "width": 120 },
      { "key": "sprint", "title": "Sprint", "type": "text", "width": 100 },
      { "key": "notes", "title": "Notes", "type": "text", "width": 300 }
    ],
    "defaultSort": { "key": "priority", "direction": "asc" },
    "frozenColumns": 2
  },
  "tags": ["breakdown", "planning", "sprint"]
}
```

### 3.3 Slides Template

A slides template defines the slide deck structure:

```json
{
  "name": "Feature Mockup Presentation",
  "type": "slides",
  "description": "Presentation template for feature mockups and design reviews",
  "schema": {
    "slides": [
      {
        "key": "title_slide",
        "layout": "title",
        "required": true,
        "description": "Title slide with feature name and team"
      },
      {
        "key": "problem_statement",
        "layout": "title-content",
        "title": "Problem Statement",
        "contentType": "bulletList",
        "required": true,
        "description": "What problem does this feature solve?"
      },
      {
        "key": "proposed_solution",
        "layout": "title-content",
        "title": "Proposed Solution",
        "contentType": "bulletList",
        "required": true,
        "description": "High-level solution approach"
      },
      {
        "key": "mockups",
        "layout": "image",
        "title": "UI Mockups",
        "contentType": "image",
        "required": false,
        "description": "Screenshots or wireframes",
        "repeatable": true
      },
      {
        "key": "architecture",
        "layout": "title-content",
        "title": "Architecture",
        "contentType": "diagram",
        "required": false,
        "description": "System architecture diagram"
      },
      {
        "key": "timeline",
        "layout": "title-content",
        "title": "Timeline & Milestones",
        "contentType": "table",
        "required": false,
        "description": "Delivery timeline"
      },
      {
        "key": "questions",
        "layout": "title-content",
        "title": "Open Questions",
        "contentType": "bulletList",
        "required": false,
        "description": "Questions for discussion"
      }
    ],
    "theme": {
      "primaryColor": "#1a73e8",
      "backgroundColor": "#ffffff",
      "fontFamily": "Inter",
      "codeFont": "JetBrains Mono"
    }
  },
  "tags": ["presentation", "mockup", "design-review"]
}
```

---

## 4. Pre-Built Template Library

The following templates should be seeded on first deployment:

| Template Name | Type | Tags | Description |
|--------------|------|------|-------------|
| Specification Document | doc | spec, planning | Feature specification with requirements, scope, constraints |
| Feature Breakdown | sheet | breakdown, planning, sprint | Story and task breakdown spreadsheet |
| Design Document | doc | design, development, review | Technical design for a user story |
| Spike Document | doc | spike, research, feasibility | Feasibility analysis and research findings |
| Performance Analysis | doc | performance, review, non-functional | Performance requirements, benchmarks, analysis |
| Security Review | doc | security, review, non-functional | Security assessment, threat model, mitigations |
| Implementation Plan | doc | implementation, planning, sprint | Step-by-step implementation plan for a feature |
| Feature Mockup Presentation | slides | presentation, mockup, design-review | Slide deck for feature mockups |
| Sprint Retrospective | doc | retro, sprint, process | Sprint retrospective notes and action items |
| Release Notes | doc | release, documentation | Release notes for a deployment |

---

## 5. Template Lifecycle

### 5.1 Creating a Template

Any user or agent can create a template:

```graphql
mutation CreateTemplate {
  createTemplate(input: {
    orgId: "org-1"
    teamId: "team-backend"  # null for org-level
    name: "API Design Document"
    description: "Template for API design reviews"
    type: doc
    schema: { ... }
    tags: ["api", "design", "backend"]
  }) {
    id
    name
  }
}
```

### 5.2 Updating a Template

Template updates do NOT retroactively change existing documents. Documents created from a template are snapshots — they capture the template structure at creation time.

```graphql
mutation UpdateTemplate {
  updateTemplate(id: "template-1", input: {
    schema: { ... }  # updated sections
    tags: ["api", "design", "backend", "review"]
  }) {
    id
    updatedAt
  }
}
```

### 5.3 Template Versioning (Future Enhancement)

In the first iteration, templates are mutable — updates overwrite the previous schema. A future enhancement could add template versioning so documents reference a specific template version.

---

## 6. Template Validation

When a document is created with a `templateId`, the system validates:

1. **Required sections present** — All sections marked `required: true` in the template must have corresponding content blocks
2. **Content type match** — Each section's `contentType` must match the template's expected type
3. **Column schema match** (for table sections) — Table content must include all columns defined in the template
4. **Section keys valid** — All provided section keys must exist in the template schema

Validation is **advisory, not blocking** — the document is created even if validation fails, but a warning is returned in the response. This allows agents to create partial documents and fill in sections incrementally.

```json
{
  "data": {
    "createDocument": {
      "id": "doc-123",
      "title": "Login API Design"
    }
  },
  "extensions": {
    "warnings": [
      { "code": "MISSING_REQUIRED_SECTION", "section": "testing_strategy" },
      { "code": "MISSING_REQUIRED_SECTION", "section": "risks" }
    ]
  }
}
```

---

## 7. Agent Workflow with Templates

### Step-by-step: Agent creates a design document

```
1. Agent receives task: "Create design doc for AUTH-123"

2. Agent fetches template:
   GET templates(name: "Design Document", type: doc)
   → Receives section definitions with descriptions

3. Agent reads the descriptions to understand what each section needs:
   - "overview": "High-level summary of the change..."
   - "technical_approach": "Detailed technical changes..."
   - "risks": "Identified risks and their mitigations..."

4. Agent analyzes the Jira story and codebase

5. Agent creates document with all sections filled:
   POST createDocument(templateId: "...", sections: [...])

6. If some sections need more research, agent creates partial doc:
   POST createDocument(templateId: "...", sections: [overview, story_context])
   → Gets warning about missing required sections

7. Agent fills remaining sections later:
   POST addContent(documentId: "...", sectionKey: "risks", ...)
   POST addContent(documentId: "...", sectionKey: "testing_strategy", ...)

8. Agent updates status:
   POST updateDocument(id: "...", status: "in_review")
```

---

## 8. Template Discovery for Agents

Agents need to efficiently find the right template. The API supports multiple discovery patterns:

```graphql
# By exact name
templates(orgId: "org-1", name: "Design Document")

# By type
templates(orgId: "org-1", type: doc)

# By tags
templates(orgId: "org-1", tags: ["security"])

# By team (team-specific templates)
templates(orgId: "org-1", teamId: "team-backend")

# Combination
templates(orgId: "org-1", teamId: "team-backend", type: doc, tags: ["design"])
```

The response includes the full schema, so the agent has everything it needs to create a compliant document in a single round trip.
