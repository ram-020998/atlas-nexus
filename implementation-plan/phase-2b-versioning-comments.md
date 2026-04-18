# Phase 2b — Version History & Comments

> **Phase**: 2b of 4b
> **Prerequisites**: Phase 2a complete (document editing and locking working)
> **Estimated Duration**: 3-4 days
> **Goal**: Every content edit creates a version history entry. Users can view and restore previous versions. Users can add, reply to, and resolve comments on documents.

---

## Status: ⬜ Not Started

**Tasks Completed**: 0 / 18

---

## Tasks

### 1. Version History — Backend Verification

- [ ] **1.1** Verify `content.service.ts` creates ContentVersion on every `updateContent` call:
  - Before updating `Content.data`, snapshot the current data into a new `ContentVersion` record
  - Include `changedBy` (current user ID) and `changeNote` (from input)
  - This should already be implemented in Phase 1b — verify and fix if needed
- [ ] **1.2** Verify `restoreContentVersion` mutation works:
  - Creates a new version from current content (preserves current state in history)
  - Replaces `Content.data` with the restored version's data
  - Returns the updated content
- [ ] **1.3** Add `contentVersions` query to `content.resolver.ts`:
  - Input: `contentId`, `pagination` (limit, offset)
  - Returns versions ordered by `createdAt DESC`
  - Include `author` relation (user who made the change)
- [ ] **1.4** Add `versionCount` field resolver to Document model:
  - Count total ContentVersion records across all Content blocks in the document

**Acceptance Criteria**:
- Every `updateContent` call creates a ContentVersion with correct data snapshot
- `contentVersions(contentId)` returns ordered list of versions
- `restoreContentVersion(versionId)` restores old data and preserves current in history
- `versionCount` on Document returns accurate total

**Files Modified**:
- `apps/api/src/modules/document/content.service.ts`
- `apps/api/src/modules/document/content.resolver.ts`
- `apps/api/src/modules/document/document.resolver.ts`

**Reference**: `requirements/08-document-management.md` § Version History

---

### 2. Version History — Frontend

- [ ] **2.1** Create VersionHistory component: `apps/web/src/components/versions/VersionHistory.tsx`
  - Fetch versions for the document: query all content blocks, get versions for each
  - Display as a timeline list:
    - Version number (auto-incremented display)
    - Author name (with 🤖 for agent)
    - Change note (if provided)
    - Timestamp (relative: "2 hours ago")
    - Section name that was changed
  - Group by section for clarity
- [ ] **2.2** Create VersionDetail component: `apps/web/src/components/versions/VersionDetail.tsx`
  - On clicking a version entry, show the content at that version
  - Render using the same SectionRenderer (read-only mode)
  - Side-by-side or toggle between "current" and "this version"
- [ ] **2.3** Create RestoreButton component:
  - "Restore this version" button on VersionDetail
  - Confirmation dialog: "This will replace the current content with this version. The current content will be saved as a new version. Continue?"
  - Call `restoreContentVersion(versionId)` mutation
  - Refresh document content after restore
- [ ] **2.4** Add "Versions" tab to document page:
  - Tab bar: Content | Comments | Versions
  - Clicking "Versions" tab shows VersionHistory component
  - Show version count badge on the tab: "Versions (12)"
- [ ] **2.5** Create `useVersionHistory` hook: `apps/web/src/hooks/useVersionHistory.ts`
  - Fetch versions for a document's content blocks
  - Handle loading and error states
  - Pagination support

**Acceptance Criteria**:
- Versions tab shows chronological list of all changes
- Each version shows author, timestamp, change note, and section
- Clicking a version shows the content at that point in time
- "Restore" button restores old content with confirmation
- After restore, current content updates and a new version is created
- Version count badge is accurate

**Files Created**:
- `apps/web/src/components/versions/VersionHistory.tsx`
- `apps/web/src/components/versions/VersionDetail.tsx`
- `apps/web/src/hooks/useVersionHistory.ts`
- `apps/web/src/app/(dashboard)/documents/[id]/versions/page.tsx`

**Reference**: `requirements/08-document-management.md` § Version History

---

### 3. Comments — Backend

- [ ] **3.1** Create `apps/api/src/modules/comment/comment.module.ts`
- [ ] **3.2** Create `comment.service.ts` with:
  - `findAll(documentId, pagination?)` — get top-level comments with replies, ordered by createdAt DESC
  - `create(input, userId)` — create comment (top-level or reply via parentId)
  - `update(id, input, userId)` — update comment body or resolved status (only author can update body)
  - `resolve(id)` — set resolved = true
  - `delete(id, userId)` — delete comment (only author can delete, cascade replies)
- [ ] **3.3** Create `comment.resolver.ts` with:
  - Query: `comments(documentId, pagination?)` — returns `PaginatedComments`
  - Mutation: `createComment(input)`, `updateComment(id, input)`, `resolveComment(id)`, `deleteComment(id)`
  - Field resolvers: `author`, `replies` (nested comments where parentId = this comment's id)
- [ ] **3.4** Create DTOs:
  - `CreateCommentInput` (documentId, parentId?, body)
  - `UpdateCommentInput` (body?, resolved?)
- [ ] **3.5** Add `commentCount` field resolver to Document:
  - Count all comments (including replies) for the document
  - Optionally: count only unresolved top-level comments

**Acceptance Criteria**:
- Comments can be created on a document
- Replies can be created on a comment (via parentId)
- Comments can be resolved/unresolved
- Comments can be deleted (only by author)
- `comments(documentId)` returns threaded comments (top-level with nested replies)
- `commentCount` on Document is accurate
- Pagination works on comments

**Files Created**:
- `apps/api/src/modules/comment/comment.module.ts`
- `apps/api/src/modules/comment/comment.service.ts`
- `apps/api/src/modules/comment/comment.resolver.ts`
- `apps/api/src/modules/comment/dto/create-comment.input.ts`
- `apps/api/src/modules/comment/dto/update-comment.input.ts`
- `apps/api/src/modules/comment/models/comment.model.ts`

**Reference**: `requirements/08-document-management.md` § Comments

---

### 4. Comments — Frontend

- [ ] **4.1** Create CommentThread component: `apps/web/src/components/comments/CommentThread.tsx`
  - Displays all top-level comments for a document
  - Each comment shows:
    - Author name + avatar (initials) + 🤖 if agent
    - Timestamp (relative)
    - Comment body (supports markdown rendering)
    - "Reply" button
    - "Resolve" button (toggle)
    - "Delete" button (only for own comments)
  - Replies are nested under parent comment with indentation
  - Resolved comments are visually dimmed with ✅ indicator
  - Toggle to show/hide resolved comments
- [ ] **4.2** Create CommentForm component: `apps/web/src/components/comments/CommentForm.tsx`
  - Text area for comment body
  - "Submit" button
  - Used for both new comments and replies
  - When replying: show "Replying to {author}" indicator with cancel button
- [ ] **4.3** Add "Comments" tab to document page:
  - Tab bar: Content | Comments (count) | Versions (count)
  - Clicking "Comments" tab shows CommentThread + CommentForm
  - Comment count badge shows unresolved count
- [ ] **4.4** Create `useComments` hook: `apps/web/src/hooks/useComments.ts`
  - Fetch comments for a document
  - Create comment mutation
  - Resolve comment mutation
  - Delete comment mutation
  - Optimistic updates for better UX (add comment immediately, sync with server)
- [ ] **4.5** Add comment count badge to DocumentCard component:
  - Show 💬 icon with count on document cards in folder/feature views

**Acceptance Criteria**:
- Comments tab shows all comments in threaded format
- Users can add new comments
- Users can reply to existing comments
- Users can resolve/unresolve comments
- Users can delete their own comments
- Resolved comments are visually distinct
- Comment count badge is accurate on document cards and tab
- Agent comments show 🤖 indicator

**Files Created/Modified**:
- `apps/web/src/components/comments/CommentThread.tsx` (new)
- `apps/web/src/components/comments/CommentForm.tsx` (new)
- `apps/web/src/components/comments/CommentItem.tsx` (new)
- `apps/web/src/hooks/useComments.ts` (new)
- `apps/web/src/app/(dashboard)/documents/[id]/comments/page.tsx` (new)
- `apps/web/src/components/documents/DocumentCard.tsx` (modified — add comment count)
- `apps/web/src/components/documents/DocumentHeader.tsx` (modified — add tab bar)

**Reference**: `requirements/08-document-management.md` § Comments

---

## Phase 2b Completion Checklist

When all tasks above are `[x]`, verify:

- [ ] Every content edit creates a version history entry
- [ ] Version history tab shows all changes with author and timestamp
- [ ] Clicking a version shows the content at that point
- [ ] Restoring a version replaces current content and preserves it in history
- [ ] Comments can be added, replied to, resolved, and deleted
- [ ] Comment threads display correctly with nesting
- [ ] Comment count badges are accurate
- [ ] Agent comments show 🤖 indicator
- [ ] Both version and comment counts show on document tab bar

**When complete**: Update `00-index.md` → Phase 2b status to ✅, then proceed to Phase 2c.
