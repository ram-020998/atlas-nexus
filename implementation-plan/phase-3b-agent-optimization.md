# Phase 3b — Agent Optimization

> **Phase**: 3b of 4b
> **Prerequisites**: Phase 3a complete (search working)
> **Estimated Duration**: 3-4 days
> **Goal**: API performance is optimized for agent workloads. DataLoader prevents N+1 queries. Rate limiting protects the system. Pagination is enforced on all list endpoints. Template scoping and discovery are refined.

---

## Status: ⬜ Not Started

**Tasks Completed**: 0 / 14

---

## Tasks

### 1. DataLoader for N+1 Prevention

- [ ] **1.1** Install `dataloader` package: `pnpm --filter api add dataloader`
- [ ] **1.2** Create DataLoader factory: `apps/api/src/common/dataloader/dataloader.module.ts`
  - Create request-scoped DataLoader instances for each entity relationship
  - DataLoaders batch multiple individual lookups into a single query
- [ ] **1.3** Implement DataLoaders for these field resolvers:
  - `Document.creator` → batch load users by ID
  - `Document.template` → batch load templates by ID
  - `Document.contents` → batch load contents by document ID
  - `Document.commentCount` → batch count comments by document ID
  - `Document.lock` → batch load locks by document ID
  - `Document.links` → batch load external links by document ID
  - `Content.versions` → batch load versions by content ID
  - `Comment.author` → batch load users by ID
  - `Comment.replies` → batch load comments by parent ID
  - `Team.features` → batch load features by team ID
  - `Feature.folders` → batch load folders by feature ID
  - `Folder.documents` → batch load documents by folder ID
- [ ] **1.4** Replace direct Prisma calls in field resolvers with DataLoader calls
- [ ] **1.5** Verify N+1 is eliminated:
  - Enable Prisma query logging (`log: ['query']`)
  - Run a query that fetches a list of documents with creators
  - Confirm: 1 query for documents + 1 query for all creators (not N queries)

**Acceptance Criteria**:
- Fetching 20 documents with creators, templates, and comment counts produces ≤5 SQL queries (not 60+)
- DataLoaders are request-scoped (no cross-request data leakage)
- All field resolvers that load related entities use DataLoaders
- Query performance is measurably improved for list queries

**Files Created/Modified**:
- `apps/api/src/common/dataloader/dataloader.module.ts` (new)
- `apps/api/src/common/dataloader/dataloader.service.ts` (new)
- All resolver files (modified — use DataLoader instead of direct Prisma calls in field resolvers)

**Reference**: `requirements/05-api-design.md` § DataLoader for N+1 Prevention

---

### 2. Rate Limiting

- [ ] **2.1** Install throttler: `pnpm --filter api add @nestjs/throttler`
- [ ] **2.2** Configure ThrottlerModule in `app.module.ts`:
  - Default: 100 requests per 60 seconds
- [ ] **2.3** Create custom throttler guard that differentiates by client type:
  - Human (JWT auth): 100 requests per minute
  - Agent (API key auth): 300 requests per minute
  - Identify client type from the auth guard context
- [ ] **2.4** Apply throttler guard globally
- [ ] **2.5** Return proper rate limit headers:
  - `X-RateLimit-Limit`
  - `X-RateLimit-Remaining`
  - `X-RateLimit-Reset`
  - Return 429 Too Many Requests when limit exceeded

**Acceptance Criteria**:
- Human users are limited to 100 requests/minute
- Agent is limited to 300 requests/minute
- Rate limit headers are included in responses
- 429 response is returned when limit is exceeded
- Rate limits reset after the window expires

**Files Created/Modified**:
- `apps/api/src/app.module.ts` (modified — add ThrottlerModule)
- `apps/api/src/common/guards/throttler.guard.ts` (new)

**Reference**: `requirements/05-api-design.md` § Rate Limiting

---

### 3. Query Complexity Limiting

- [ ] **3.1** Install complexity plugin: `pnpm --filter api add graphql-query-complexity`
- [ ] **3.2** Configure query complexity in GraphQL module:
  - Maximum query depth: 5 levels
  - Maximum complexity score: 1000
  - Assign complexity costs:
    - Scalar fields: 1
    - Object fields: 2
    - List fields: 5 × estimated size
    - Nested lists: multiplicative
- [ ] **3.3** Return clear error message when complexity limit is exceeded:
  - "Query complexity of X exceeds maximum allowed complexity of 1000"

**Acceptance Criteria**:
- Deeply nested queries (depth > 5) are rejected
- Overly complex queries (score > 1000) are rejected
- Normal agent queries (fetch template, create document, search) pass complexity checks
- Error message clearly states the issue and limits

**Files Modified**:
- `apps/api/src/app.module.ts` (add complexity plugin configuration)

**Reference**: `requirements/05-api-design.md` § Query Complexity Limits

---

### 4. Pagination Enforcement

- [ ] **4.1** Enforce pagination on all list queries:
  - `documents` — default limit: 20, max limit: 100
  - `comments` — default limit: 20, max limit: 100
  - `contentVersions` — default limit: 20, max limit: 50
  - `search` — default limit: 20, max limit: 100
  - `templates` — default limit: 50, max limit: 100
  - `teams`, `features`, `folders` — no pagination needed (small lists)
- [ ] **4.2** Validate pagination input:
  - `limit` must be > 0 and ≤ max
  - `offset` must be ≥ 0
  - If limit exceeds max, clamp to max (don't error)
- [ ] **4.3** Ensure all paginated responses include `total` and `hasMore`:
  - `total`: total count matching the filter (without pagination)
  - `hasMore`: `offset + items.length < total`

**Acceptance Criteria**:
- All list queries have default pagination
- Requesting limit > max returns max items (clamped, not errored)
- `total` and `hasMore` are accurate in all paginated responses
- Agent can paginate through large result sets

**Files Modified**:
- All service files with list queries (enforce defaults and max limits)
- All resolver files with list queries (validate pagination input)

---

### 5. Template Scoping & Discovery Refinement

- [ ] **5.1** Implement template resolution order in `template.service.ts`:
  - When `teamId` is provided: search team-level templates first, then org-level
  - When only `orgId` is provided: search org-level templates only
  - When `tags` are provided: filter by tags at any level
  - When `name` is provided: partial match (case-insensitive ILIKE)
- [ ] **5.2** Verify agent can create templates via API:
  - Agent (Kiro) can call `createTemplate` mutation
  - Template is attributed to Kiro as creator
- [ ] **5.3** Add tag autocomplete query:
  - `templateTags(orgId): [String!]!` — returns all unique tags used across templates
  - Used by frontend for tag filter autocomplete
- [ ] **5.4** Update frontend template library to use refined scoping:
  - Show scope indicator on template cards: "Org-wide" or "Team: Auth Team"
  - Tag autocomplete in filter

**Acceptance Criteria**:
- Template search with `teamId` returns team-level templates first, then org-level
- Template name search is case-insensitive partial match
- Agent can create templates
- `templateTags` query returns all unique tags
- Frontend shows template scope and has tag autocomplete

**Files Modified**:
- `apps/api/src/modules/template/template.service.ts` (refine search logic)
- `apps/api/src/modules/template/template.resolver.ts` (add templateTags query)
- `apps/web/src/app/(dashboard)/templates/page.tsx` (add scope indicator, tag autocomplete)

**Reference**: `requirements/06-template-system.md` § Template Scoping

---

## Phase 3b Completion Checklist

When all tasks above are `[x]`, verify:

- [ ] DataLoader eliminates N+1 queries (verify with Prisma query logging)
- [ ] Rate limiting works for both human and agent clients
- [ ] 429 response returned when rate limit exceeded
- [ ] Deeply nested or overly complex queries are rejected
- [ ] All list queries have pagination with correct `total` and `hasMore`
- [ ] Template scoping returns team-level before org-level
- [ ] Agent can create templates
- [ ] Tag autocomplete works in template library

**When complete**: Update `00-index.md` → Phase 3b status to ✅, then proceed to Phase 4a.
