# Phase 1c — Frontend — Read-Only Views

> **Phase**: 1c of 4b
> **Prerequisites**: Phase 1b complete (all API resolvers working)
> **Estimated Duration**: 4-5 days
> **Goal**: Humans can log in, browse the hierarchy, and view documents (doc, sheet, slides) in the browser. All content is read-only in this phase.

---

## Status: ⬜ Not Started

**Tasks Completed**: 0 / 20

---

## Tasks

### 1. Next.js App Initialization

- [ ] **1.1** Initialize Next.js 14 app in `apps/web/` with App Router and TypeScript
  - Install dependencies: `@apollo/client`, `graphql`
  - Install UI: `tailwindcss`, `postcss`, `autoprefixer`
  - Install shadcn/ui: `npx shadcn-ui@latest init`
- [ ] **1.2** Configure `apps/web/tsconfig.json` with path alias for `@atlas-nexus/shared`
- [ ] **1.3** Configure Tailwind CSS (`tailwind.config.ts`, `globals.css`)
- [ ] **1.4** Create Apollo Client provider:
  - `apps/web/src/lib/apollo-client.ts` — create Apollo Client instance pointing to `http://localhost:4000/graphql`
  - `apps/web/src/lib/apollo-provider.tsx` — React context provider wrapping the app
  - Include JWT token from localStorage in Authorization header
  - Include error handling for 401 (redirect to login)
- [ ] **1.5** Verify: `pnpm --filter web dev` starts Next.js at `http://localhost:3000`

**Acceptance Criteria**:
- Next.js starts without errors
- Tailwind CSS classes render correctly
- Apollo Client connects to the backend GraphQL API

**Files Created**:
- `apps/web/package.json`
- `apps/web/tsconfig.json`
- `apps/web/tailwind.config.ts`
- `apps/web/postcss.config.js`
- `apps/web/src/app/globals.css`
- `apps/web/src/app/layout.tsx` (root layout with Apollo provider)
- `apps/web/src/lib/apollo-client.ts`
- `apps/web/src/lib/apollo-provider.tsx`

**Reference**: `requirements/03-system-architecture.md` § Technology Stack — Frontend

---

### 2. Authentication Pages

- [ ] **2.1** Create login page: `apps/web/src/app/(auth)/login/page.tsx`
  - Email and password form
  - Call `POST /auth/login` on submit
  - Store JWT in localStorage
  - Redirect to `/dashboard` on success
  - Show error message on failure
- [ ] **2.2** Create auth layout: `apps/web/src/app/(auth)/layout.tsx`
  - Centered card layout for auth pages
  - No sidebar or header
- [ ] **2.3** Create auth utility: `apps/web/src/lib/auth.ts`
  - `getToken()` — read JWT from localStorage
  - `setToken(token)` — store JWT
  - `removeToken()` — clear JWT (logout)
  - `isAuthenticated()` — check if token exists and not expired
- [ ] **2.4** Create auth redirect middleware or hook:
  - If not authenticated, redirect to `/login`
  - If authenticated and on `/login`, redirect to `/dashboard`

**Acceptance Criteria**:
- Login page renders with email/password form
- Successful login stores JWT and redirects to dashboard
- Failed login shows error message
- Unauthenticated users are redirected to login
- Logout clears token and redirects to login

**Files Created**:
- `apps/web/src/app/(auth)/login/page.tsx`
- `apps/web/src/app/(auth)/layout.tsx`
- `apps/web/src/lib/auth.ts`

**Reference**: `requirements/11-authentication.md` § Human User Authentication

---

### 3. Dashboard Layout

- [ ] **3.1** Create dashboard layout: `apps/web/src/app/(dashboard)/layout.tsx`
  - Header bar at top
  - Collapsible sidebar on left
  - Main content area on right
  - Wrap with auth check (redirect to login if not authenticated)
- [ ] **3.2** Create Header component: `apps/web/src/components/layout/Header.tsx`
  - Logo/app name ("Atlas Nexus") on left
  - Search bar in center (placeholder — functional in Phase 3a)
  - User avatar (initials) + dropdown menu (logout) on right
- [ ] **3.3** Create Sidebar component: `apps/web/src/components/layout/Sidebar.tsx`
  - Fetch teams on mount: `teams(orgId)` query
  - Render team list as expandable tree nodes
  - On team expand: fetch `features(teamId)` and render as child nodes
  - On feature expand: fetch folder tree with documents
  - Document nodes show type icon (📄 doc, 📊 sheet, 🎞️ slides)
  - Click on document navigates to `/documents/[id]`
  - "Templates" section at bottom linking to `/templates`
  - Collapse/expand toggle button
- [ ] **3.4** Create Breadcrumb component: `apps/web/src/components/layout/Breadcrumb.tsx`
  - Renders: Org > Team > Feature > Folder > Document
  - Each segment is a clickable link

**Acceptance Criteria**:
- Dashboard layout renders with header, sidebar, and main content area
- Sidebar loads teams and expands to show features → folders → documents
- Clicking a document in sidebar navigates to the document page
- Sidebar is collapsible
- Breadcrumb shows correct hierarchy path

**Files Created**:
- `apps/web/src/app/(dashboard)/layout.tsx`
- `apps/web/src/app/(dashboard)/page.tsx` (dashboard home)
- `apps/web/src/components/layout/Header.tsx`
- `apps/web/src/components/layout/Sidebar.tsx`
- `apps/web/src/components/layout/Breadcrumb.tsx`

**Reference**: `requirements/07-frontend-architecture.md` § Layout Structure

---

### 4. Team & Feature Pages

- [ ] **4.1** Create teams list page: `apps/web/src/app/(dashboard)/teams/page.tsx`
  - Grid of team cards showing name, description, feature count, member count
- [ ] **4.2** Create team detail page: `apps/web/src/app/(dashboard)/teams/[teamId]/page.tsx`
  - Team name and description
  - List of features with status badges and document counts
  - Team members list
- [ ] **4.3** Create feature detail page: `apps/web/src/app/(dashboard)/teams/[teamId]/features/[featureId]/page.tsx`
  - Feature name, description, status badge
  - Folder tree with documents
  - Each document shows: title, type icon, status badge, last updated, creator

**Acceptance Criteria**:
- Teams page shows all teams as cards
- Team detail shows features and members
- Feature detail shows folder tree with documents
- Clicking a document navigates to `/documents/[id]`
- Status badges render with correct colors (draft=gray, in_review=yellow, approved=green, archived=red)

**Files Created**:
- `apps/web/src/app/(dashboard)/teams/page.tsx`
- `apps/web/src/app/(dashboard)/teams/[teamId]/page.tsx`
- `apps/web/src/app/(dashboard)/teams/[teamId]/features/[featureId]/page.tsx`
- `apps/web/src/components/documents/DocumentCard.tsx`
- `apps/web/src/components/documents/DocumentStatusBadge.tsx`

**Reference**: `requirements/10-folder-and-hierarchy.md` § Sidebar Navigation

---

### 5. Document Page — Type Detection & Routing

- [ ] **5.1** Create document page: `apps/web/src/app/(dashboard)/documents/[id]/page.tsx`
  - Fetch document by ID: `document(id)` with contents, lock, links
  - Detect document type from `document.type`
  - Render appropriate viewer component based on type:
    - `doc` → `DocViewer`
    - `sheet` → `SheetViewer`
    - `slides` → `SlidesViewer`
- [ ] **5.2** Create document header component: `apps/web/src/components/documents/DocumentHeader.tsx`
  - Title
  - Status badge
  - Type icon
  - Creator name (with 🤖 indicator if agent)
  - Last updated timestamp
  - External links as clickable badges
  - Tab bar: Content | Comments (placeholder) | Versions (placeholder)

**Acceptance Criteria**:
- Document page loads and detects type correctly
- Document header shows all metadata
- Correct viewer component renders based on type
- Agent-created documents show 🤖 indicator

**Files Created**:
- `apps/web/src/app/(dashboard)/documents/[id]/page.tsx`
- `apps/web/src/components/documents/DocumentHeader.tsx`

**Reference**: `requirements/07-frontend-architecture.md` § Document Editor Details

---

### 6. Doc Viewer (Read-Only Rich Text)

- [ ] **6.1** Install TipTap: `@tiptap/react`, `@tiptap/starter-kit`, `@tiptap/extension-code-block-lowlight`
- [ ] **6.2** Create DocViewer: `apps/web/src/components/editors/DocViewer.tsx`
  - Receives document contents (array of Content objects)
  - Renders each section in order:
    - Section title (from sectionKey or template section title)
    - Content rendered by type:
      - `richtext` → TipTap editor in read-only mode (editable: false)
      - `table` → HTML table or simple grid (read-only)
      - `diagram` → Mermaid renderer
      - `code` → Syntax-highlighted code block
  - Sections are visually separated with headers
- [ ] **6.3** Create DiagramRenderer: `apps/web/src/components/editors/DiagramRenderer.tsx`
  - Install `mermaid`
  - Render Mermaid source as SVG
  - Show caption below diagram
- [ ] **6.4** Create CodeBlockRenderer: `apps/web/src/components/editors/CodeBlockRenderer.tsx`
  - Syntax highlighting using Shiki or Prism
  - Show filename and caption
  - Copy button

**Acceptance Criteria**:
- Doc-type documents render all sections with correct formatting
- Rich text content shows headings, paragraphs, lists, bold, italic, links
- Table sections render as readable tables
- Mermaid diagrams render as SVG
- Code blocks have syntax highlighting
- All content is read-only (no editing possible)

**Files Created**:
- `apps/web/src/components/editors/DocViewer.tsx`
- `apps/web/src/components/editors/DiagramRenderer.tsx`
- `apps/web/src/components/editors/CodeBlockRenderer.tsx`
- `apps/web/src/components/editors/SectionRenderer.tsx` (dispatches to correct renderer by contentType)

**Reference**: `requirements/07-frontend-architecture.md` § Doc Editor (TipTap)

---

### 7. Sheet Viewer (Read-Only Grid)

- [ ] **7.1** Install AG Grid: `ag-grid-community`, `ag-grid-react`
- [ ] **7.2** Create SheetViewer: `apps/web/src/components/editors/SheetViewer.tsx`
  - Receives content data (columns + rows from Content.data)
  - Map columns from content data to AG Grid column definitions
  - Map rows to AG Grid row data
  - Read-only mode (no cell editing)
  - Enable sorting and filtering on all columns
  - Support frozen columns (from template schema)
  - Auto-size columns to fit content

**Acceptance Criteria**:
- Sheet-type documents render as a spreadsheet grid
- Columns match the content data schema
- Rows display all data correctly
- Sorting and filtering work on all columns
- Grid is read-only
- Large datasets (100+ rows) render without performance issues

**Files Created**:
- `apps/web/src/components/editors/SheetViewer.tsx`

**Reference**: `requirements/07-frontend-architecture.md` § Sheet Editor (AG Grid)

---

### 8. Slides Viewer (Read-Only Presentation)

- [ ] **8.1** Install Reveal.js: `reveal.js`
- [ ] **8.2** Create SlidesViewer: `apps/web/src/components/editors/SlidesViewer.tsx`
  - Receives content data (array of slide Content objects)
  - Render each slide using Reveal.js
  - Support slide layouts: title, title-content
  - Render content types within slides: bullet lists, tables, diagrams
  - Navigation: arrow keys, click, previous/next buttons
  - Slide counter: "Slide 2 of 7"
  - Fullscreen button
  - Thumbnail strip at bottom (optional — can be deferred)

**Acceptance Criteria**:
- Slides-type documents render as a presentation
- Navigation between slides works (arrows, click)
- Slide counter shows current position
- Fullscreen mode works
- Mermaid diagrams render within slides
- All content is read-only

**Files Created**:
- `apps/web/src/components/editors/SlidesViewer.tsx`

**Reference**: `requirements/07-frontend-architecture.md` § Slides Viewer (Reveal.js)

---

### 9. Template Library Page

- [ ] **9.1** Create template library page: `apps/web/src/app/(dashboard)/templates/page.tsx`
  - Fetch all templates: `templates(orgId)`
  - Display as cards with: name, type icon, description, tags, section count
  - Filter by type (doc, sheet, slides)
  - Filter by tags
  - Search by name
- [ ] **9.2** Create template detail page: `apps/web/src/app/(dashboard)/templates/[id]/page.tsx`
  - Show template name, description, type, tags
  - Show schema structure: list of sections with their content types and descriptions
  - For sheet templates: show column definitions
  - For slides templates: show slide structure

**Acceptance Criteria**:
- Template library shows all seeded templates
- Filtering by type and tags works
- Template detail shows full schema structure in a readable format
- Templates are browsable without editing capability (editing in Phase 2)

**Files Created**:
- `apps/web/src/app/(dashboard)/templates/page.tsx`
- `apps/web/src/app/(dashboard)/templates/[id]/page.tsx`
- `apps/web/src/components/templates/TemplateCard.tsx`

**Reference**: `requirements/06-template-system.md` § Template Discovery

---

### 10. GraphQL Queries & Hooks

- [ ] **10.1** Create GraphQL query definitions: `apps/web/src/lib/graphql/queries.ts`
  - All queries used by the frontend (teams, features, folders, documents, templates, etc.)
- [ ] **10.2** Create GraphQL mutation definitions: `apps/web/src/lib/graphql/mutations.ts`
  - Login mutation (used by auth page)
- [ ] **10.3** Create custom hooks:
  - `useTeams(orgId)` — fetch teams
  - `useFeature(id)` — fetch feature with folder tree
  - `useDocument(id)` — fetch document with contents
  - `useTemplates(filters)` — fetch templates with filters

**Acceptance Criteria**:
- All GraphQL operations are centralized in query/mutation files
- Custom hooks handle loading, error, and data states
- Apollo cache is used effectively (cache-first for templates, cache-and-network for documents)

**Files Created**:
- `apps/web/src/lib/graphql/queries.ts`
- `apps/web/src/lib/graphql/mutations.ts`
- `apps/web/src/hooks/useTeams.ts`
- `apps/web/src/hooks/useFeature.ts`
- `apps/web/src/hooks/useDocument.ts`
- `apps/web/src/hooks/useTemplates.ts`

---

## Phase 1c Completion Checklist

When all tasks above are `[x]`, verify:

- [ ] Login page works — user can authenticate and reach dashboard
- [ ] Sidebar shows team → feature → folder → document hierarchy
- [ ] Clicking a document opens the correct viewer (doc/sheet/slides)
- [ ] Doc viewer renders rich text, tables, diagrams, and code blocks
- [ ] Sheet viewer renders spreadsheet grid with sorting/filtering
- [ ] Slides viewer renders presentation with navigation
- [ ] Template library shows all 10 seeded templates
- [ ] Breadcrumb navigation works throughout the app
- [ ] All content is read-only (no editing possible)
- [ ] Agent-created content shows 🤖 indicator

**When complete**: Update `00-index.md` → Phase 1c status to ✅, then proceed to Phase 2a.
