# Phase 2c — Status Workflow & External Links

> **Phase**: 2c of 4b
> **Prerequisites**: Phase 2b complete (versioning and comments working)
> **Estimated Duration**: 2-3 days
> **Goal**: Documents have status workflows with visual indicators. External links (Jira, GitHub, Figma) can be attached to documents. Document metadata is editable.

---

## Status: ⬜ Not Started

**Tasks Completed**: 0 / 14

---

## Tasks

### 1. Document Status Workflow — Backend

- [ ] **1.1** Verify `updateDocument` mutation supports status changes:
  - `updateDocument(id, { status: "in_review" })` should work
  - Valid statuses: `draft`, `in_review`, `approved`, `archived`
  - Any status can transition to any other status (no enforced workflow in first iteration)
  - Status change should update `updatedAt` timestamp
- [ ] **1.2** Add status filtering to `documents` query:
  - `documents(filter: { status: in_review })` returns only documents in review
  - Verify this works in combination with other filters (type, featureId, teamId)

**Acceptance Criteria**:
- Document status can be changed via `updateDocument` mutation
- Status filtering works in document queries
- `updatedAt` is updated on status change

**Files Modified**:
- `apps/api/src/modules/document/document.service.ts` (verify)
- `apps/api/src/modules/document/document.resolver.ts` (verify)

**Reference**: `requirements/08-document-management.md` § Document Status Workflow

---

### 2. Document Status — Frontend

- [ ] **2.1** Create StatusDropdown component: `apps/web/src/components/documents/StatusDropdown.tsx`
  - Dropdown showing all status options with colored indicators:
    - `draft` — Gray dot
    - `in_review` — Yellow dot
    - `approved` — Green dot
    - `archived` — Red dot
  - Current status is highlighted
  - Clicking a status calls `updateDocument` mutation
  - Show confirmation for `archived` status ("Archive this document?")
- [ ] **2.2** Add StatusDropdown to DocumentHeader toolbar
  - Visible in both view and edit modes
  - Status change doesn't require document lock
- [ ] **2.3** Update DocumentStatusBadge component:
  - Consistent colored badges across all views (document page, cards, lists)
  - Colors: draft=gray, in_review=yellow/amber, approved=green, archived=red/muted
- [ ] **2.4** Add status filter to feature detail page:
  - Filter buttons or dropdown: All | Draft | In Review | Approved | Archived
  - Filters the document list within the feature

**Acceptance Criteria**:
- Status dropdown allows changing document status
- Status badges show correct colors everywhere
- Archive confirmation dialog works
- Status filter on feature page works
- Status changes are reflected immediately in sidebar and document lists

**Files Created/Modified**:
- `apps/web/src/components/documents/StatusDropdown.tsx` (new)
- `apps/web/src/components/documents/DocumentHeader.tsx` (modified)
- `apps/web/src/components/documents/DocumentStatusBadge.tsx` (modified)
- `apps/web/src/app/(dashboard)/teams/[teamId]/features/[featureId]/page.tsx` (modified — add filter)

**Reference**: `requirements/08-document-management.md` § Document Status Workflow

---

### 3. External Links — Backend

- [ ] **3.1** Create external link resolvers (may already be part of document module):
  - Mutation: `createExternalLink(input: { documentId, title, url, linkType }): ExternalLink!`
  - Mutation: `deleteExternalLink(id): Boolean!`
  - Field resolver on Document: `links` returns all ExternalLink records
- [ ] **3.2** Validate link types: `jira`, `github`, `figma`, `confluence`, `other`
- [ ] **3.3** Validate URL format in CreateExternalLinkInput

**Acceptance Criteria**:
- External links can be created on a document
- External links can be deleted
- `document(id)` returns links with title, url, and linkType
- Invalid URLs are rejected
- Invalid link types are rejected

**Files Modified**:
- `apps/api/src/modules/document/document.resolver.ts` (add link mutations)
- `apps/api/src/modules/document/document.service.ts` (add link CRUD)

**Reference**: `requirements/08-document-management.md` § External Links

---

### 4. External Links — Frontend

- [ ] **4.1** Create ExternalLinkBadge component: `apps/web/src/components/documents/ExternalLinkBadge.tsx`
  - Clickable badge with icon based on link type:
    - `jira` — 🎫 Jira icon
    - `github` — 🐙 GitHub icon
    - `figma` — 🎨 Figma icon
    - `confluence` — 📘 Confluence icon
    - `other` — 🔗 Generic link icon
  - Shows title text
  - Opens URL in new tab on click
- [ ] **4.2** Create AddLinkForm component: `apps/web/src/components/documents/AddLinkForm.tsx`
  - Inline form or modal with fields: Title, URL, Link Type (dropdown)
  - "Add Link" button calls `createExternalLink` mutation
  - Validation: URL format, required fields
- [ ] **4.3** Add external links section to DocumentHeader:
  - Display existing links as badges
  - "Add Link" button opens AddLinkForm
  - "×" button on each badge to delete link (with confirmation)
- [ ] **4.4** Display external links on DocumentCard in list views (compact — just icons)

**Acceptance Criteria**:
- External links display as clickable badges in document header
- Links open in new tab
- Users can add new links via form
- Users can delete links
- Link type icons are correct
- Links show on document cards in list views

**Files Created/Modified**:
- `apps/web/src/components/documents/ExternalLinkBadge.tsx` (new)
- `apps/web/src/components/documents/AddLinkForm.tsx` (new)
- `apps/web/src/components/documents/DocumentHeader.tsx` (modified)
- `apps/web/src/components/documents/DocumentCard.tsx` (modified)

**Reference**: `requirements/08-document-management.md` § External Links

---

### 5. Document Metadata Editing

- [ ] **5.1** Create MetadataEditor component: `apps/web/src/components/documents/MetadataEditor.tsx`
  - Displays document metadata as key-value pairs
  - Editable: click to edit values, add new key-value pairs, delete pairs
  - Common fields shown as labeled inputs: Sprint, Story ID, Priority
  - Custom fields as generic key-value inputs
  - Save calls `updateDocument(id, { metadata: {...} })`
- [ ] **5.2** Add MetadataEditor to document page (below header or in a collapsible panel)

**Acceptance Criteria**:
- Document metadata is displayed as key-value pairs
- Users can edit existing metadata values
- Users can add new metadata fields
- Users can remove metadata fields
- Changes are saved to the backend
- Metadata is queryable by agents (verified via GraphQL Playground)

**Files Created**:
- `apps/web/src/components/documents/MetadataEditor.tsx`

---

### 6. Breadcrumb Navigation

- [ ] **6.1** Implement full breadcrumb on document page:
  - Format: `Org > Team > Feature > Folder > Document Title`
  - Each segment is a clickable link navigating to that level
  - Fetch breadcrumb data from document's folder → feature → team → org chain
  - Handle nested folders (show full path)
- [ ] **6.2** Add breadcrumb to feature and team pages as well

**Acceptance Criteria**:
- Breadcrumb shows full hierarchy path on every page
- Each segment is clickable and navigates correctly
- Nested folders show full path
- Breadcrumb updates when navigating between documents

**Files Modified**:
- `apps/web/src/components/layout/Breadcrumb.tsx` (implement fully)
- `apps/web/src/app/(dashboard)/documents/[id]/page.tsx` (add breadcrumb data)

**Reference**: `requirements/07-frontend-architecture.md` § Layout Components

---

## Phase 2c Completion Checklist

When all tasks above are `[x]`, verify:

- [ ] Document status can be changed via dropdown
- [ ] Status badges show correct colors everywhere
- [ ] Status filter works on feature pages
- [ ] External links can be added, viewed, and deleted
- [ ] Link badges show correct icons and open in new tab
- [ ] Document metadata is editable
- [ ] Breadcrumb navigation works on all pages
- [ ] All changes persist to backend

**When complete**: Update `00-index.md` → Phase 2c status to ✅, then proceed to Phase 3a.
