# Atlas Nexus — Implementation Plan Index

> **This is the master tracker for the Atlas Nexus project.**
> Each phase links to a detailed plan document with granular tasks.
> Mark tasks as `[x]` when completed. Update this index when a phase is done.

---

## Project Overview

| Field | Value |
|-------|-------|
| Project | Atlas Nexus |
| Description | Agent-native document management platform |
| Repo | `/repo/atlas-nexus` |
| Requirements | `/repo/atlas-nexus/requirements/` (12 documents) |
| Tech Stack | NestJS + Next.js + PostgreSQL + Prisma + GraphQL |
| Estimated Timeline | 8-10 weeks |

---

## Phase Tracker

| # | Phase | Document | Status | Tasks | Completed |
|---|-------|----------|--------|-------|-----------|
| 1a | Project Setup & Data Layer | [phase-1a-project-setup.md](./phase-1a-project-setup.md) | ⬜ Not Started | 18 | 0 |
| 1b | Core API — CRUD Resolvers | [phase-1b-core-api.md](./phase-1b-core-api.md) | ⬜ Not Started | 22 | 0 |
| 1c | Frontend — Read-Only Views | [phase-1c-frontend-readonly.md](./phase-1c-frontend-readonly.md) | ⬜ Not Started | 20 | 0 |
| 2a | Document Editing | [phase-2a-document-editing.md](./phase-2a-document-editing.md) | ⬜ Not Started | 18 | 0 |
| 2b | Version History & Comments | [phase-2b-versioning-comments.md](./phase-2b-versioning-comments.md) | ⬜ Not Started | 18 | 0 |
| 2c | Status Workflow & External Links | [phase-2c-status-links.md](./phase-2c-status-links.md) | ⬜ Not Started | 14 | 0 |
| 3a | Full-Text Search | [phase-3a-search.md](./phase-3a-search.md) | ⬜ Not Started | 16 | 0 |
| 3b | Agent Optimization | [phase-3b-agent-optimization.md](./phase-3b-agent-optimization.md) | ⬜ Not Started | 14 | 0 |
| 4a | UI Polish & UX | [phase-4a-ui-polish.md](./phase-4a-ui-polish.md) | ⬜ Not Started | 16 | 0 |
| 4b | Documentation & Deployment | [phase-4b-docs-deployment.md](./phase-4b-docs-deployment.md) | ⬜ Not Started | 14 | 0 |

**Total Tasks: 170** | **Completed: 0**

---

## Status Legend

| Icon | Meaning |
|------|---------|
| ⬜ | Not Started |
| 🟡 | In Progress |
| ✅ | Completed |
| ⏸️ | Blocked / Paused |

---

## Phase Dependencies

```
Phase 1a (Setup) ──→ Phase 1b (API) ──→ Phase 1c (Frontend)
                                              │
                                              ▼
                     Phase 2a (Editing) ──→ Phase 2b (Versioning) ──→ Phase 2c (Status)
                                                                           │
                                                                           ▼
                                              Phase 3a (Search) ──→ Phase 3b (Agent Opt)
                                                                           │
                                                                           ▼
                                              Phase 4a (Polish) ──→ Phase 4b (Docs)
```

- Each phase must be completed before its dependent phase begins
- Phases within the same number (e.g., 2a, 2b, 2c) are sequential
- Do NOT skip phases — later phases depend on earlier ones

---

## How to Use This Plan

### For the Agent (Kiro)

1. **Before starting work**: Read this index to find the current active phase
2. **Open the phase document**: Read all tasks, acceptance criteria, and file references
3. **Work through tasks in order**: Tasks within a phase are ordered by dependency
4. **Mark tasks complete**: Change `- [ ]` to `- [x]` in the phase document
5. **Update this index**: When all tasks in a phase are done, change status to ✅ and update the completed count
6. **Move to next phase**: Only after the current phase is fully complete

### For the Human

1. Check this index to see overall progress
2. Open any phase document to see detailed task status
3. Review completed work against acceptance criteria
4. Add notes or blockers in the phase documents as needed

---

## Key File References

| Reference | Path |
|-----------|------|
| Requirements | `requirements/01-problem-statement.md` through `requirements/12-build-phases.md` |
| Prisma Schema | `apps/api/src/prisma/schema.prisma` |
| GraphQL Schema | Auto-generated from NestJS resolvers |
| Docker Compose | `docker-compose.yml` |
| API Entry Point | `apps/api/src/main.ts` |
| Web Entry Point | `apps/web/src/app/layout.tsx` |
| Shared Types | `packages/shared/src/types/` |
| Seed Script | `apps/api/prisma/seed.ts` |
