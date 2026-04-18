# Phase 3a — Full-Text Search

> **Phase**: 3a of 4b
> **Prerequisites**: Phase 2c complete (status, links, metadata working)
> **Estimated Duration**: 3-4 days
> **Goal**: Full-text search across all documents and content. Search results with highlighting and ranking. Metadata-based filtering on document lists. Global search bar with keyboard shortcut.

---

## Status: ⬜ Not Started

**Tasks Completed**: 0 / 16

---

## Tasks

### 1. PostgreSQL Full-Text Search Setup

- [ ] **1.1** Create a Prisma migration to add search vector columns and triggers:
  - Add `search_vector tsvector` column to `documents` table
  - Add `search_vector tsvector` column to `contents` table
  - Create GIN indexes on both search vector columns
  - Create trigger function `update_document_search_vector()`:
    - Builds vector from: `setweight(title, 'A') || setweight(metadata::text, 'B')`
    - Fires on INSERT and UPDATE of documents
  - Create trigger function `update_content_search_vector()`:
    - Extracts searchable text based on content_type:
      - `richtext` → extract all text nodes from ProseMirror JSON
      - `table` → concatenate all cell values
      - `code` → code content + filename
      - `diagram` → mermaid source + caption
    - Fires on INSERT and UPDATE of contents
  - Run triggers on existing data to backfill search vectors
- [ ] **1.2** Create the migration file: `apps/api/prisma/migrations/xxx_add_search_vectors/migration.sql`
  - Use raw SQL migration (Prisma doesn't support tsvector natively)
- [ ] **1.3** Verify search vectors are populated:
  - Insert a test document via GraphQL
  - Query: `SELECT search_vector FROM documents WHERE id = '...'`
  - Confirm vector contains expected terms

**Acceptance Criteria**:
- `search_vector` columns exist on documents and contents tables
- GIN indexes are created
- Triggers fire on INSERT and UPDATE
- Search vectors contain correct weighted terms
- Existing data is backfilled

**Files Created**:
- `apps/api/prisma/migrations/xxx_add_search_vectors/migration.sql`

**Reference**: `requirements/04-data-model.md` § Full-Text Search Setup, `requirements/09-search-and-retrieval.md` § Search Vector Updates

---

### 2. Search Service — Backend

- [ ] **2.1** Create `apps/api/src/modules/search/search.module.ts`
- [ ] **2.2** Create `search.service.ts` with:
  - `search(query, filters?, limit?, offset?)`:
    - Build `tsquery` from user input using `plainto_tsquery('english', query)`
    - Search across `documents.search_vector` and `contents.search_vector`
    - Join documents with contents to search both
    - Apply optional filters: type, status, teamId, featureId
    - Rank results using `ts_rank()` with title weighted 2x higher
    - Generate highlights using `ts_headline()` with `MaxWords=30, MinWords=15`
    - Return: document, highlights (field + snippet), score
    - Paginate with limit/offset
    - Return total count for pagination
  - Use Prisma `$queryRaw` for the search query (tsvector operations aren't supported by Prisma's query builder)
- [ ] **2.3** Create `search.resolver.ts` with:
  - Query: `search(input: SearchInput!): PaginatedSearchResults!`
  - SearchInput: `{ query, type?, status?, teamId?, featureId?, limit?, offset? }`
  - SearchResult: `{ document, highlights: [{ field, snippet }], score }`
- [ ] **2.4** Create DTOs and models:
  - `SearchInput`
  - `SearchResult` model
  - `SearchHighlight` model
  - `PaginatedSearchResults` model

**Acceptance Criteria**:
- `search(input: { query: "payment gateway" })` returns matching documents
- Results are ranked by relevance (title matches score higher)
- Highlights show matched terms with surrounding context
- Filters narrow results correctly (type, status, team, feature)
- Pagination works with correct total count
- Empty query returns empty results (not all documents)
- Search handles special characters gracefully

**Files Created**:
- `apps/api/src/modules/search/search.module.ts`
- `apps/api/src/modules/search/search.service.ts`
- `apps/api/src/modules/search/search.resolver.ts`
- `apps/api/src/modules/search/dto/search.input.ts`
- `apps/api/src/modules/search/models/search-result.model.ts`

**Reference**: `requirements/09-search-and-retrieval.md` § Full-Text Search

---

### 3. Global Search Bar — Frontend

- [ ] **3.1** Create GlobalSearchBar component: `apps/web/src/components/search/GlobalSearchBar.tsx`
  - Search input in the header
  - Keyboard shortcut: `Cmd+K` (Mac) / `Ctrl+K` (Windows) opens/focuses search
  - Debounced input (300ms) — don't search on every keystroke
  - Quick results dropdown (top 5 results) below the search bar
  - "View all results" link navigates to `/search?q=...`
  - `Escape` closes the dropdown
  - Show recent searches (stored in localStorage)
- [ ] **3.2** Create `useSearch` hook: `apps/web/src/hooks/useSearch.ts`
  - Debounced search query
  - Loading state
  - Results with highlights
  - Pagination support (for full search page)
- [ ] **3.3** Update Header component to include GlobalSearchBar

**Acceptance Criteria**:
- `Cmd+K` opens/focuses the search bar
- Typing shows quick results after 300ms debounce
- Quick results show document title, type icon, team/feature path, and snippet
- Clicking a result navigates to the document
- "View all results" navigates to search page
- `Escape` closes the dropdown
- Empty input shows recent searches

**Files Created/Modified**:
- `apps/web/src/components/search/GlobalSearchBar.tsx` (new)
- `apps/web/src/hooks/useSearch.ts` (new)
- `apps/web/src/components/layout/Header.tsx` (modified — add search bar)

**Reference**: `requirements/07-frontend-architecture.md` § Search Components

---

### 4. Search Results Page — Frontend

- [ ] **4.1** Create search page: `apps/web/src/app/(dashboard)/search/page.tsx`
  - Full search results with filters
  - Search input at top (pre-filled from URL query param)
  - Results list below
- [ ] **4.2** Create SearchFilters component: `apps/web/src/components/search/SearchFilters.tsx`
  - Filter by document type: All | Doc | Sheet | Slides
  - Filter by status: All | Draft | In Review | Approved | Archived
  - Filter by team: dropdown of all teams
  - Filter by feature: dropdown (filtered by selected team)
  - Filters update URL query params and re-run search
- [ ] **4.3** Create SearchResultItem component: `apps/web/src/components/search/SearchResultItem.tsx`
  - Document title with type icon
  - Path: Team > Feature > Folder
  - Status badge
  - Last updated timestamp
  - Highlighted snippet with matched terms in `<mark>` tags
  - Relevance score (optional — can show as a subtle indicator)
  - Click navigates to document
- [ ] **4.4** Implement pagination on search results:
  - "Load more" button or infinite scroll
  - Show "X of Y results"

**Acceptance Criteria**:
- Search page shows results with highlights
- Filters narrow results in real-time
- URL reflects search query and filters (shareable/bookmarkable)
- Pagination loads more results
- No results state shows helpful message
- Results are ranked by relevance

**Files Created**:
- `apps/web/src/app/(dashboard)/search/page.tsx`
- `apps/web/src/components/search/SearchFilters.tsx`
- `apps/web/src/components/search/SearchResultItem.tsx`

**Reference**: `requirements/09-search-and-retrieval.md` § Search UX

---

### 5. Document List Filtering & Sorting

- [ ] **5.1** Add filter bar to document list views (feature page, folder page):
  - Filter by type: All | Doc | Sheet | Slides
  - Filter by status: All | Draft | In Review | Approved
  - Filter by creator: All | Me | Agent (Kiro)
- [ ] **5.2** Add sort options to document list views:
  - Sort by: Title (A-Z) | Last Updated | Created Date | Status
  - Sort direction toggle (asc/desc)
- [ ] **5.3** Update document list queries to pass filter and sort parameters to the API
- [ ] **5.4** Persist filter/sort preferences in URL query params

**Acceptance Criteria**:
- Document lists can be filtered by type, status, and creator
- Document lists can be sorted by title, date, or status
- Filters and sorts are reflected in URL (shareable)
- Filters combine correctly (e.g., type=doc AND status=draft)

**Files Modified**:
- `apps/web/src/app/(dashboard)/teams/[teamId]/features/[featureId]/page.tsx`
- `apps/web/src/components/documents/DocumentList.tsx` (add filter/sort controls)

**Reference**: `requirements/09-search-and-retrieval.md` § Metadata Queries

---

## Phase 3a Completion Checklist

When all tasks above are `[x]`, verify:

- [ ] Full-text search returns relevant results across all document types
- [ ] Search results are ranked (title matches score higher)
- [ ] Highlights show matched terms in context
- [ ] `Cmd+K` opens search bar with quick results
- [ ] Search page shows full results with filters
- [ ] Filters work: type, status, team, feature
- [ ] Document lists have filter and sort controls
- [ ] Search handles edge cases: empty query, special characters, no results
- [ ] Agent can search via GraphQL API

**When complete**: Update `00-index.md` → Phase 3a status to ✅, then proceed to Phase 3b.
