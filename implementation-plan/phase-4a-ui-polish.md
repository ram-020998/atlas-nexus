# Phase 4a — UI Polish & UX

> **Phase**: 4a of 4b
> **Prerequisites**: Phase 3b complete (search and optimization working)
> **Estimated Duration**: 3-4 days
> **Goal**: The application feels polished and production-ready. Loading states, error handling, empty states, confirmation dialogs, keyboard shortcuts, and visual refinements are implemented.

---

## Status: ⬜ Not Started

**Tasks Completed**: 0 / 16

---

## Tasks

### 1. Loading States & Skeleton Screens

- [ ] **1.1** Create skeleton components for each major view:
  - `DocumentSkeleton` — placeholder for document page (header + content blocks)
  - `DocumentListSkeleton` — placeholder for document cards in a list
  - `SidebarSkeleton` — placeholder for sidebar tree
  - `CommentSkeleton` — placeholder for comment thread
- [ ] **1.2** Apply skeletons to all pages that fetch data:
  - Sidebar: show skeleton while teams/features load
  - Document page: show skeleton while document loads
  - Feature page: show skeleton while document list loads
  - Search page: show skeleton while results load
  - Template library: show skeleton while templates load
- [ ] **1.3** Add loading spinners for mutations:
  - Save button: show spinner while saving
  - Status change: show spinner while updating
  - Comment submit: show spinner while posting
  - Lock acquire: show spinner while acquiring

**Acceptance Criteria**:
- Every page shows a skeleton/placeholder while data loads (no blank screens)
- Mutation buttons show loading state and are disabled during the operation
- Skeletons match the layout of the actual content

**Files Created**:
- `apps/web/src/components/ui/DocumentSkeleton.tsx`
- `apps/web/src/components/ui/DocumentListSkeleton.tsx`
- `apps/web/src/components/ui/SidebarSkeleton.tsx`
- `apps/web/src/components/ui/CommentSkeleton.tsx`

---

### 2. Error Handling

- [ ] **2.1** Create global error boundary: `apps/web/src/components/ui/ErrorBoundary.tsx`
  - Catches React rendering errors
  - Shows friendly error message with "Try Again" button
  - Logs error details to console
- [ ] **2.2** Create GraphQL error handler in Apollo Client:
  - 401 errors → redirect to login
  - 429 errors → show "Rate limit exceeded, please wait" toast
  - Network errors → show "Connection error" toast with retry
  - `DOCUMENT_LOCKED` → show lock holder info in toast
  - `NOT_FOUND` → show 404 page
  - Generic errors → show error toast with message
- [ ] **2.3** Create 404 page: `apps/web/src/app/not-found.tsx`
  - "Document not found" or "Page not found" message
  - Link back to dashboard
- [ ] **2.4** Add error states to all data-fetching components:
  - Show error message with retry button when a query fails
  - Don't crash the entire page — show error inline where the data would be

**Acceptance Criteria**:
- No unhandled errors crash the application
- 401 redirects to login
- Network errors show retry option
- `DOCUMENT_LOCKED` shows helpful message with lock holder
- 404 page renders for invalid routes/IDs
- Error boundary catches rendering errors

**Files Created/Modified**:
- `apps/web/src/components/ui/ErrorBoundary.tsx` (new)
- `apps/web/src/app/not-found.tsx` (new)
- `apps/web/src/lib/apollo-client.ts` (modified — add error link)

---

### 3. Empty States

- [ ] **3.1** Create empty state components for each view:
  - No teams: "No teams yet. Create your first team to get started."
  - No features: "No features in this team. Create a feature to organize your documents."
  - No documents: "No documents in this folder. Create a document or let your agent create one."
  - No comments: "No comments yet. Start a discussion about this document."
  - No versions: "No version history. Edits will be tracked here."
  - No search results: "No results found for '{query}'. Try different keywords."
  - No templates: "No templates available. Create a template to standardize your documents."
- [ ] **3.2** Each empty state includes:
  - Illustrative icon or illustration
  - Descriptive message
  - Action button where applicable ("Create Team", "New Document", etc.)

**Acceptance Criteria**:
- Every list view shows a helpful empty state when there's no data
- Empty states include actionable next steps
- Empty states don't look like errors

**Files Created**:
- `apps/web/src/components/ui/EmptyState.tsx` (reusable component with icon, message, action props)

---

### 4. Confirmation Dialogs

- [ ] **4.1** Create ConfirmDialog component: `apps/web/src/components/ui/ConfirmDialog.tsx`
  - Modal with title, message, confirm button, cancel button
  - Confirm button can be styled as destructive (red) for delete actions
  - Supports custom button labels
- [ ] **4.2** Add confirmation dialogs to all destructive actions:
  - Delete document: "Delete '{title}'? This cannot be undone."
  - Delete folder: "Delete '{name}' and all its contents? This cannot be undone."
  - Delete feature: "Delete '{name}' and all its documents? This cannot be undone."
  - Delete team: "Delete '{name}' and all its features? This cannot be undone."
  - Delete comment: "Delete this comment?"
  - Archive document: "Archive '{title}'? It will be hidden from default views."
  - Force release lock: "Force release the lock held by {name}?"
  - Restore version: "Restore this version? Current content will be saved as a new version."

**Acceptance Criteria**:
- All destructive actions require confirmation
- Confirm dialog clearly states what will happen
- Cancel returns to previous state without action
- Destructive confirm buttons are visually distinct (red)

**Files Created**:
- `apps/web/src/components/ui/ConfirmDialog.tsx`

---

### 5. Toast Notifications

- [ ] **5.1** Install toast library or use shadcn/ui toast component
- [ ] **5.2** Add toast notifications for:
  - Success: "Document saved", "Comment added", "Status updated", "Link added"
  - Error: "Failed to save", "Lock acquisition failed", "Rate limit exceeded"
  - Info: "Lock expires in 5 minutes", "Document updated by another user"
- [ ] **5.3** Position toasts in bottom-right corner, auto-dismiss after 4 seconds

**Acceptance Criteria**:
- Success actions show green toast
- Error actions show red toast
- Toasts auto-dismiss and can be manually dismissed
- Multiple toasts stack correctly

**Files Created/Modified**:
- `apps/web/src/components/ui/Toaster.tsx` (new or from shadcn)
- `apps/web/src/app/layout.tsx` (modified — add Toaster)

---

### 6. Keyboard Shortcuts

- [ ] **6.1** Implement global keyboard shortcuts:
  - `Cmd+K` / `Ctrl+K` — Focus search bar
  - `Cmd+S` / `Ctrl+S` — Save current document (when in edit mode)
  - `Escape` — Exit edit mode / close modals / close search dropdown
- [ ] **6.2** Prevent default browser behavior for `Cmd+S` when in edit mode
- [ ] **6.3** Show keyboard shortcut hints in tooltips (e.g., search bar placeholder: "Search... ⌘K")

**Acceptance Criteria**:
- `Cmd+K` focuses search from anywhere in the app
- `Cmd+S` saves the document when editing
- `Escape` closes modals and exits edit mode
- Shortcuts don't interfere with text editing in TipTap/AG Grid

**Files Created**:
- `apps/web/src/hooks/useKeyboardShortcuts.ts`

---

### 7. Visual Refinements

- [ ] **7.1** Document card views:
  - Grid view (cards) and list view (rows) toggle
  - Persist preference in localStorage
- [ ] **7.2** User avatars:
  - Initials-based avatar (first letter of first and last name)
  - Consistent color based on user ID hash
  - Show in header, comments, version history, document creator
- [ ] **7.3** Agent indicator:
  - 🤖 badge on all agent-created content
  - "Kiro" name with robot emoji in comments, versions, document creator
  - Subtle visual distinction (e.g., slight background tint on agent comments)
- [ ] **7.4** Responsive sidebar:
  - Collapse to icons at narrow widths (< 1024px)
  - Full expand on wider screens
  - Toggle button to manually collapse/expand
  - Persist preference in localStorage

**Acceptance Criteria**:
- Grid/list view toggle works and persists
- User avatars show consistently across the app
- Agent content is visually distinguishable
- Sidebar collapses responsively and manually

**Files Created/Modified**:
- `apps/web/src/components/ui/Avatar.tsx` (new)
- `apps/web/src/components/documents/DocumentList.tsx` (modified — add view toggle)
- `apps/web/src/components/layout/Sidebar.tsx` (modified — responsive collapse)

---

## Phase 4a Completion Checklist

When all tasks above are `[x]`, verify:

- [ ] Every page has loading skeletons (no blank screens during load)
- [ ] Errors are handled gracefully with retry options
- [ ] Empty states show helpful messages with action buttons
- [ ] All destructive actions have confirmation dialogs
- [ ] Toast notifications appear for success/error actions
- [ ] `Cmd+K` focuses search, `Cmd+S` saves, `Escape` closes
- [ ] Grid/list view toggle works
- [ ] User avatars and agent indicators display correctly
- [ ] Sidebar collapses responsively

**When complete**: Update `00-index.md` → Phase 4a status to ✅, then proceed to Phase 4b.
