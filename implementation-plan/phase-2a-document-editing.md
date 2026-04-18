# Phase 2a — Document Editing

> **Phase**: 2a of 4b
> **Prerequisites**: Phase 1c complete (read-only frontend working)
> **Estimated Duration**: 4-5 days
> **Goal**: Humans can edit doc-type and sheet-type documents in the browser. Document locking prevents concurrent edits. Changes are saved to the backend.

---

## Status: ⬜ Not Started

**Tasks Completed**: 0 / 18

---

## Tasks

### 1. Document Locking — Backend

- [ ] **1.1** Create `apps/api/src/modules/document/lock.service.ts` with:
  - `acquireLock(documentId, userId)`:
    - If unlocked → create lock with `expiresAt = now + 30 minutes`
    - If locked by same user → renew lock (reset expiresAt)
    - If locked by another user and NOT expired → throw `DOCUMENT_LOCKED` error with lock details
    - If locked by another user and expired → delete old lock, create new lock
  - `releaseLock(documentId, userId)`:
    - Only the lock holder can release
    - Delete the lock record
  - `forceReleaseLock(documentId)`:
    - Delete lock regardless of who holds it
  - `getLock(documentId)`:
    - Return current lock with user info, or null if unlocked
  - `renewLock(documentId, userId)`:
    - Reset expiresAt to now + 30 minutes (called on save)
- [ ] **1.2** Add lock mutations to `document.resolver.ts`:
  - `acquireLock(documentId): DocumentLock!`
  - `releaseLock(documentId): Boolean!`
  - `forceReleaseLock(documentId): Boolean!`
- [ ] **1.3** Add lock check to `updateContent` mutation:
  - If document is locked by a different user → reject with `DOCUMENT_LOCKED`
  - If document is locked by the requesting user or unlocked → allow update
  - Agent (Kiro) updates: allowed if document is unlocked, rejected if locked by a human
- [ ] **1.4** Create background cleanup for expired locks:
  - Option A: Lazy cleanup — check and delete expired locks on every `acquireLock` call
  - Option B: Scheduled task using `@nestjs/schedule` (run every 5 minutes)
  - Choose Option A for simplicity in first iteration

**Acceptance Criteria**:
- `acquireLock` grants lock to requesting user
- `acquireLock` on already-locked document returns `DOCUMENT_LOCKED` error with lock holder info
- `acquireLock` on expired lock grants new lock
- `releaseLock` only works for the lock holder
- `forceReleaseLock` works for any user
- `updateContent` is rejected when document is locked by another user
- Expired locks are cleaned up on next lock attempt

**Files Created/Modified**:
- `apps/api/src/modules/document/lock.service.ts` (new)
- `apps/api/src/modules/document/document.resolver.ts` (modified — add lock mutations)
- `apps/api/src/modules/document/content.service.ts` (modified — add lock check)

**Reference**: `requirements/08-document-management.md` § Document Locking

---

### 2. Document Locking — Frontend

- [ ] **2.1** Create `useDocumentLock` hook: `apps/web/src/hooks/useDocumentLock.ts`
  - `acquireLock(documentId)` — call mutation, handle errors
  - `releaseLock(documentId)` — call mutation
  - `lockStatus` — current lock state (unlocked, locked-by-me, locked-by-other)
  - Poll lock status every 60 seconds while in edit mode
  - Auto-renew lock on save (call `acquireLock` again to reset expiry)
- [ ] **2.2** Create LockIndicator component: `apps/web/src/components/documents/LockIndicator.tsx`
  - If unlocked: show nothing or "Available for editing"
  - If locked by current user: show "🔒 Locked by you — expires in X min"
  - If locked by another user: show "🔒 Locked by {name} until {time}"
- [ ] **2.3** Add edit mode toggle to DocumentHeader:
  - "Edit" button visible when document is unlocked or locked by current user
  - Clicking "Edit" calls `acquireLock`, then switches to edit mode
  - "Done Editing" button releases lock and switches back to view mode
  - If lock acquisition fails, show error toast with lock holder info
- [ ] **2.4** Handle navigation away while editing:
  - On route change or tab close: release lock
  - Show "unsaved changes" warning if there are pending edits
  - Use `beforeunload` event and Next.js route change detection

**Acceptance Criteria**:
- "Edit" button acquires lock and switches to edit mode
- Lock indicator shows correct status
- "Done Editing" releases lock and returns to view mode
- Navigating away releases the lock
- Cannot enter edit mode if another user holds the lock
- Lock auto-renews while editing

**Files Created/Modified**:
- `apps/web/src/hooks/useDocumentLock.ts` (new)
- `apps/web/src/components/documents/LockIndicator.tsx` (new)
- `apps/web/src/components/documents/DocumentHeader.tsx` (modified — add edit/done buttons)
- `apps/web/src/app/(dashboard)/documents/[id]/page.tsx` (modified — add edit mode state)

**Reference**: `requirements/07-frontend-architecture.md` § Edit Flow & Locking UX

---

### 3. Doc Editor — TipTap Editable Mode

- [ ] **3.1** Create DocEditor component: `apps/web/src/components/editors/DocEditor.tsx`
  - Extends DocViewer with editable TipTap instances
  - Each `richtext` section gets its own TipTap editor instance
  - Props: `content`, `editable`, `onSave(sectionKey, data)`
  - TipTap extensions:
    - StarterKit (headings, bold, italic, lists, blockquote, code)
    - Link
    - Placeholder ("Start typing...")
    - CodeBlockLowlight (syntax highlighting in code blocks)
    - Table (for inline tables within rich text)
- [ ] **3.2** Create EditorToolbar component: `apps/web/src/components/editors/EditorToolbar.tsx`
  - Formatting buttons: Bold, Italic, Strikethrough
  - Block buttons: H1, H2, H3, Bullet List, Ordered List, Blockquote, Code Block
  - Insert buttons: Link, Horizontal Rule
  - Undo/Redo
  - Toolbar appears above the active section when editing
- [ ] **3.3** Implement save logic for doc sections:
  - On blur (user clicks outside section): auto-save that section
  - Manual "Save" button in document toolbar: save all modified sections
  - Call `updateContent(documentId, sectionKey, { data, changeNote })` for each changed section
  - Show save indicator: "Saving..." → "Saved ✓" → fade out
  - Track which sections have unsaved changes
- [ ] **3.4** Update document page to switch between DocViewer (view mode) and DocEditor (edit mode)

**Acceptance Criteria**:
- Rich text sections are editable with full formatting toolbar
- Typing, formatting, and list creation work correctly
- Auto-save on blur saves the section to the backend
- Manual save button saves all modified sections
- Save indicator shows save status
- TipTap JSON output is stored correctly in Content.data
- Switching from edit to view mode shows the saved content

**Files Created/Modified**:
- `apps/web/src/components/editors/DocEditor.tsx` (new)
- `apps/web/src/components/editors/EditorToolbar.tsx` (new)
- `apps/web/src/app/(dashboard)/documents/[id]/page.tsx` (modified — toggle between viewer/editor)

**Reference**: `requirements/07-frontend-architecture.md` § Doc Editor (TipTap)

---

### 4. Sheet Editor — AG Grid Editable Mode

- [ ] **4.1** Create SheetEditor component: `apps/web/src/components/editors/SheetEditor.tsx`
  - Extends SheetViewer with editable cells
  - Props: `content`, `editable`, `onSave(data)`
  - Cell editing based on column type:
    - `text` → text input
    - `number` → number input
    - `select` → dropdown with options from column definition
  - Row operations:
    - Add row button (adds empty row at bottom)
    - Delete row (right-click context menu or delete button per row)
    - Row reordering (drag handle — optional, can defer)
- [ ] **4.2** Implement auto-save for sheet edits:
  - Debounce saves by 2 seconds after last cell edit
  - On save: collect all row data from AG Grid, call `updateContent` with full data
  - Show save indicator
- [ ] **4.3** Update document page to switch between SheetViewer and SheetEditor based on edit mode

**Acceptance Criteria**:
- Sheet cells are editable in edit mode
- Text, number, and select cell editors work correctly
- New rows can be added
- Rows can be deleted
- Auto-save fires 2 seconds after last edit
- Full row data is saved to Content.data
- Switching from edit to view mode shows saved data

**Files Created/Modified**:
- `apps/web/src/components/editors/SheetEditor.tsx` (new)
- `apps/web/src/app/(dashboard)/documents/[id]/page.tsx` (modified — add sheet edit mode)

**Reference**: `requirements/07-frontend-architecture.md` § Sheet Editor (AG Grid)

---

### 5. Table Sections Within Doc-Type Documents

- [ ] **5.1** Create InlineTableEditor component: `apps/web/src/components/editors/InlineTableEditor.tsx`
  - Used for `table` content type sections within doc-type documents
  - Same AG Grid editable behavior as SheetEditor but embedded within the doc layout
  - Smaller, more compact styling to fit within a document section
  - Column definitions come from the content data (or template schema)
- [ ] **5.2** Update SectionRenderer to use InlineTableEditor for `table` sections in edit mode
- [ ] **5.3** Implement save logic: same debounced auto-save as SheetEditor

**Acceptance Criteria**:
- Table sections within doc-type documents are editable in edit mode
- Cells support text, number, and select editing
- Rows can be added and deleted
- Auto-save works for inline tables
- Table sections render correctly in both view and edit modes

**Files Created/Modified**:
- `apps/web/src/components/editors/InlineTableEditor.tsx` (new)
- `apps/web/src/components/editors/SectionRenderer.tsx` (modified — add edit mode for tables)

---

### 6. Create New Document Flow

- [ ] **6.1** Create "New Document" page: `apps/web/src/app/(dashboard)/documents/new/page.tsx`
  - Step 1: Select folder (pre-selected if navigated from a folder)
  - Step 2: Select template (template picker with search and filters) or "Blank Document"
  - Step 3: Enter title and optional metadata
  - Step 4: Create document via `createDocument` mutation
  - Redirect to the new document page in edit mode
- [ ] **6.2** Create TemplatePicker component: `apps/web/src/components/templates/TemplatePicker.tsx`
  - Modal or inline selector
  - Shows template cards with name, type, description, tags
  - Filter by type and tags
  - Search by name
  - Select template → shows section preview
- [ ] **6.3** Add "New Document" button to folder views and feature pages

**Acceptance Criteria**:
- User can create a new document from a template
- User can create a blank document (no template)
- Template picker shows all available templates with filters
- New document is created and user is redirected to it in edit mode
- Document is created with empty sections matching the template schema

**Files Created**:
- `apps/web/src/app/(dashboard)/documents/new/page.tsx`
- `apps/web/src/components/templates/TemplatePicker.tsx`

---

## Phase 2a Completion Checklist

When all tasks above are `[x]`, verify:

- [ ] Document locking works — only one user can edit at a time
- [ ] Lock indicator shows correct status for all states
- [ ] Doc-type documents are editable with rich text toolbar
- [ ] Auto-save on blur works for doc sections
- [ ] Sheet-type documents are editable with cell editing
- [ ] Auto-save with debounce works for sheet edits
- [ ] Table sections within docs are editable
- [ ] New documents can be created from templates
- [ ] Navigating away releases the lock
- [ ] All saves persist to the backend and are visible on page reload

**When complete**: Update `00-index.md` → Phase 2a status to ✅, then proceed to Phase 2b.
