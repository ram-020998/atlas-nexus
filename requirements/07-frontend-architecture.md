# 07 — Frontend Architecture

## 1. Overview

The AgentDocs frontend is a Next.js 14 application using the App Router. It serves as the human interface for viewing, editing, and managing documents created by agents and team members. The frontend communicates exclusively with the NestJS backend via GraphQL (Apollo Client).

The frontend renders three distinct document experiences from the same structured data:
- **Doc View** — Rich text editor (TipTap) for document-type content
- **Sheet View** — Editable spreadsheet grid (AG Grid) for sheet-type content
- **Slides View** — Read-only presentation viewer (Reveal.js) for slides-type content

---

## 2. Page Structure & Routing

```
/                                    → Redirect to /dashboard
/login                               → Login page
/register                            → Registration page

/dashboard                           → Home: recent documents, activity
/teams                               → List all teams in the org
/teams/[teamId]                      → Team detail: features list, members
/teams/[teamId]/features/[featureId] → Feature detail: folder tree, documents
/documents/[documentId]              → Document viewer/editor (auto-detects type)
/documents/[documentId]/comments     → Document comments tab
/documents/[documentId]/versions     → Document version history
/documents/new                       → Create new document (select template)
/templates                           → Template library browser
/templates/[templateId]              → Template detail/editor
/templates/new                       → Create new template
/search                              → Global search page
/settings                            → User settings, org settings
```

---

## 3. Layout Structure

```
┌─────────────────────────────────────────────────────────────────┐
│  Header                                                          │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │ Logo  │  Search Bar  │  Org Selector  │  User Avatar       │ │
│  └─────────────────────────────────────────────────────────────┘ │
├──────────────┬──────────────────────────────────────────────────┤
│  Sidebar     │  Main Content Area                               │
│              │                                                   │
│  Teams       │  ┌─────────────────────────────────────────────┐ │
│  ├─ Team A   │  │  Breadcrumb: Org > Team > Feature > Doc    │ │
│  │  ├─ Feat1 │  ├─────────────────────────────────────────────┤ │
│  │  │  ├─📄  │  │                                             │ │
│  │  │  ├─📊  │  │  Document Content                          │ │
│  │  │  └─📄  │  │  (Doc Editor / Sheet Grid / Slides Viewer) │ │
│  │  └─ Feat2 │  │                                             │ │
│  ├─ Team B   │  │                                             │ │
│  │  └─ ...   │  │                                             │ │
│  │           │  │                                             │ │
│  Templates   │  │                                             │ │
│  ├─ Spec     │  │                                             │ │
│  ├─ Design   │  │                                             │ │
│  └─ ...      │  │                                             │ │
│              │  └─────────────────────────────────────────────┘ │
│              │  ┌─────────────────────────────────────────────┐ │
│              │  │  Tab Bar: Content | Comments | Versions     │ │
│              │  └─────────────────────────────────────────────┘ │
└──────────────┴──────────────────────────────────────────────────┘
```

---

## 4. Core Components

### 4.1 Layout Components

| Component | Description |
|-----------|-------------|
| `AppLayout` | Root layout with header + sidebar + main area |
| `Header` | Top bar with search, org selector, user menu |
| `Sidebar` | Collapsible navigation tree: teams → features → folders → documents |
| `Breadcrumb` | Context breadcrumb: Org > Team > Feature > Folder > Document |
| `TabBar` | Document sub-navigation: Content, Comments, Versions |

### 4.2 Document Components

| Component | Description |
|-----------|-------------|
| `DocumentPage` | Main document page — detects type and renders appropriate editor |
| `DocumentHeader` | Title, status badge, lock indicator, metadata, external links |
| `DocumentToolbar` | Edit/save/lock buttons, status change dropdown |
| `DocEditor` | TipTap-based rich text editor for doc-type documents |
| `SheetEditor` | AG Grid-based spreadsheet for sheet-type documents |
| `SlidesViewer` | Reveal.js-based read-only presentation viewer |
| `SectionRenderer` | Renders a single content section based on its contentType |
| `DiagramRenderer` | Renders Mermaid diagrams from text source |
| `CodeBlockRenderer` | Syntax-highlighted code block |

### 4.3 Navigation Components

| Component | Description |
|-----------|-------------|
| `TeamList` | Grid/list of teams in the org |
| `FeatureList` | List of features in a team with status badges |
| `FolderTree` | Recursive folder tree within a feature |
| `DocumentList` | List of documents in a folder with type icons, status, date |
| `DocumentCard` | Card view of a document (title, type, status, last updated) |

### 4.4 Template Components

| Component | Description |
|-----------|-------------|
| `TemplateLibrary` | Browse/search templates with filters (type, tags, scope) |
| `TemplateCard` | Preview card showing template name, type, tags, section count |
| `TemplateEditor` | Form for creating/editing template schemas |
| `TemplatePicker` | Modal for selecting a template when creating a new document |

### 4.5 Collaboration Components

| Component | Description |
|-----------|-------------|
| `CommentThread` | Threaded comment display with replies |
| `CommentForm` | Text input for adding a comment or reply |
| `CommentItem` | Single comment with author, timestamp, resolve button |
| `VersionHistory` | List of content versions with timestamps and authors |
| `VersionDiff` | Side-by-side or inline diff between two versions |
| `LockIndicator` | Shows who has the document locked and when it expires |

### 4.6 Search Components

| Component | Description |
|-----------|-------------|
| `GlobalSearchBar` | Search input in the header with keyboard shortcut (Cmd+K) |
| `SearchPage` | Full search results page with filters |
| `SearchResultItem` | Single search result with title, snippet, type badge, feature |
| `SearchFilters` | Filter panel: type, status, team, feature |

---

## 5. Document Editor Details

### 5.1 Doc Editor (TipTap)

The doc editor renders a document as a series of sections, each with its own editor instance based on the section's content type.

```
┌─────────────────────────────────────────────────┐
│  📄 Login API - Technical Design                 │
│  Status: Draft  │  🔒 Locked by You  │  Save    │
├─────────────────────────────────────────────────┤
│                                                   │
│  ┌─ Overview ──────────────────────────────────┐ │
│  │  [TipTap Rich Text Editor]                   │ │
│  │  This document describes the technical...    │ │
│  └──────────────────────────────────────────────┘ │
│                                                   │
│  ┌─ Story Context ─────────────────────────────┐ │
│  │  [TipTap Rich Text Editor]                   │ │
│  │  Jira: AUTH-123                              │ │
│  └──────────────────────────────────────────────┘ │
│                                                   │
│  ┌─ API Changes ───────────────────────────────┐ │
│  │  [AG Grid - Inline Table]                    │ │
│  │  Endpoint  │ Method │ Description │ Breaking │ │
│  │  /auth/... │ POST   │ New endpt   │ No       │ │
│  └──────────────────────────────────────────────┘ │
│                                                   │
│  ┌─ Architecture Diagram ──────────────────────┐ │
│  │  [Mermaid Rendered SVG]                      │ │
│  │  ┌──────┐    ┌──────┐    ┌──────┐           │ │
│  │  │Client│───>│ API  │───>│  DB  │           │ │
│  │  └──────┘    └──────┘    └──────┘           │ │
│  └──────────────────────────────────────────────┘ │
│                                                   │
│  ┌─ Risks & Mitigations ──────────────────────┐ │
│  │  [AG Grid - Inline Table]                    │ │
│  │  Risk     │ Severity │ Mitigation            │ │
│  │  Brute... │ High     │ Rate limiting         │ │
│  └──────────────────────────────────────────────┘ │
│                                                   │
└───────────────────────────────────────────────────┘
```

TipTap configuration:
- Extensions: StarterKit, Table, CodeBlock (with Shiki), Placeholder, Link, Image
- Output format: JSON (ProseMirror document structure) — stored directly in `Content.data`
- Read mode: Renders as non-editable rich text
- Edit mode: Full TipTap editor with toolbar (bold, italic, headings, lists, code, links)

### 5.2 Sheet Editor (AG Grid)

For sheet-type documents, the entire document is rendered as a single spreadsheet grid.

```
┌─────────────────────────────────────────────────────────────┐
│  📊 Login Feature - Breakdown                                │
│  Status: Draft  │  🔒 Locked by You  │  Save  │  + Add Row  │
├─────────────────────────────────────────────────────────────┤
│  Story ID │ Story Title │ Task          │ Est │ Status      │
├───────────┼─────────────┼───────────────┼─────┼─────────────┤
│  AUTH-1   │ User Login  │ Login API     │  3  │ In Progress │
│  AUTH-1   │ User Login  │ JWT tokens    │  2  │ Todo        │
│  AUTH-2   │ Password    │ Reset flow    │  5  │ Backlog     │
│  AUTH-2   │ Password    │ Email service │  3  │ Backlog     │
│           │             │               │     │             │
│           │             │               │     │             │
└─────────────────────────────────────────────────────────────┘
```

AG Grid configuration:
- Column definitions derived from template schema or content data
- Editable cells with type-appropriate editors (text input, number input, dropdown for select)
- Row operations: add, delete, reorder
- Sorting and filtering on all columns
- Frozen columns support (from template schema)
- Auto-save on cell edit (debounced)

### 5.3 Slides Viewer (Reveal.js)

For slides-type documents, content is rendered as a read-only presentation.

```
┌─────────────────────────────────────────────────────────────┐
│  🎞️ Login Feature - Mockup Presentation                     │
│  Status: Approved  │  Slide 2 of 7  │  ◀ ▶  │  Fullscreen  │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  ┌─────────────────────────────────────────────────────┐    │
│  │                                                       │    │
│  │              Problem Statement                        │    │
│  │                                                       │    │
│  │  • Users currently cannot self-serve password reset   │    │
│  │  • Support tickets for password issues: 200/month     │    │
│  │  • Average resolution time: 4 hours                   │    │
│  │                                                       │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                               │
│  Slide thumbnails:  [1] [2] [3] [4] [5] [6] [7]            │
│                                                               │
└─────────────────────────────────────────────────────────────┘
```

Reveal.js configuration:
- Slides generated from content blocks (each slide = one Content record)
- Navigation: arrow keys, click, thumbnail strip
- Fullscreen mode
- Theme from template schema
- Mermaid diagrams rendered inline
- Tables rendered as HTML tables within slides

---

## 6. State Management

### 6.1 Apollo Client Cache

Apollo Client serves as the primary state management layer:

- **Normalized cache** — Entities are cached by `__typename:id`, so a document fetched in the sidebar is reused when opened
- **Cache policies**:
  - Templates: `cache-first` (rarely change)
  - Documents list: `cache-and-network` (show cached, refresh in background)
  - Document content: `network-only` when editing (always fresh)
  - Comments: `cache-and-network`

### 6.2 Local State

Minimal local state managed via React `useState`/`useReducer`:

- Sidebar collapsed/expanded state
- Current edit mode (viewing vs editing)
- Unsaved changes flag
- Lock status polling

### 6.3 Key Hooks

```typescript
// Document operations
useDocument(id: string)           // Fetch document with contents
useUpdateContent(docId, sectionKey) // Update a section with auto-versioning
useDocumentLock(docId)            // Acquire/release/check lock status

// Navigation
useFeatureTree(featureId)         // Folder tree for sidebar
useTeams(orgId)                   // Team list

// Templates
useTemplates(filters)             // Template discovery
useTemplate(id)                   // Single template with schema

// Search
useSearch(query, filters)         // Full-text search with debounce

// Comments
useComments(docId)                // Comment thread for a document
useCreateComment(docId)           // Add comment mutation
```

---

## 7. Edit Flow & Locking UX

### 7.1 View Mode (Default)

When a user opens a document:
1. Document loads in read-only mode
2. All sections are rendered but not editable
3. "Edit" button is visible in the toolbar
4. Lock status is displayed (if locked by someone else)

### 7.2 Entering Edit Mode

```
User clicks "Edit"
    │
    ├─ Document is unlocked
    │   → API: acquireLock(documentId)
    │   → Lock acquired (30 min expiry)
    │   → UI switches to edit mode
    │   → TipTap/AG Grid become editable
    │
    └─ Document is locked by someone else
        → Show message: "Locked by {name} until {time}"
        → Edit button disabled
        → Option to "Request unlock" (future)
```

### 7.3 Saving Changes

- **Doc type**: Auto-save on blur (when user clicks outside a section) + manual save button
- **Sheet type**: Auto-save on cell edit (debounced 2 seconds)
- Each save creates a new ContentVersion automatically
- Unsaved changes indicator in the toolbar

### 7.4 Exiting Edit Mode

```
User clicks "Done Editing" or navigates away
    → API: releaseLock(documentId)
    → UI switches back to view mode
    → Final save of any pending changes
```

### 7.5 Lock Expiry

- Locks expire after 30 minutes of inactivity
- Frontend polls lock status every 5 minutes
- If lock is about to expire (< 5 min remaining), show warning
- User can extend lock by continuing to edit (auto-renew on save)

---

## 8. Responsive Design

The application targets desktop browsers (1280px+) as the primary viewport. Tablet support (768px+) is a secondary concern. Mobile is out of scope.

- Sidebar collapses to icons at < 1024px
- Document content takes full width when sidebar is collapsed
- AG Grid uses horizontal scrolling for wide spreadsheets
- Slides viewer scales to fit container width

---

## 9. Accessibility

- All interactive elements are keyboard navigable
- ARIA labels on custom components (editor toolbar, grid cells)
- Color contrast meets WCAG 2.1 AA standards
- Focus management when switching between view/edit modes
- Screen reader support for document structure (headings, sections)
- shadcn/ui components are accessible by default

---

## 10. Performance Optimizations

| Optimization | Implementation |
|-------------|----------------|
| Code splitting | Dynamic imports for TipTap, AG Grid, Reveal.js — only loaded when needed |
| Lazy sections | Document sections load progressively (above-fold first) |
| Virtual scrolling | AG Grid virtualizes rows for large spreadsheets |
| Image optimization | Next.js Image component for any embedded images |
| Cache | Apollo Client normalized cache reduces redundant API calls |
| Debounced saves | Auto-save debounced to prevent excessive API calls |
| Prefetching | Next.js link prefetching for sidebar navigation |
