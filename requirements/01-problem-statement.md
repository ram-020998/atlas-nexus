# 01 — Problem Statement

## 1. Executive Summary

Modern software development teams increasingly rely on AI agents (such as Kiro) to automate documentation, planning, design, and implementation workflows. However, the current tooling ecosystem forces agents to interact with human-centric document formats (Google Docs, Sheets, Slides) through format-specific APIs, creating significant overhead in both creation and retrieval of information. This document analyzes the core problems with the current approach and establishes the need for an agent-native document management platform.

---

## 2. Current Workflow Analysis

### 2.1 The Software Development Documentation Lifecycle

A typical feature development lifecycle involves the following documentation stages:

1. **Specification Phase**
   - Product Owner drafts a Specification Document (Google Doc)
   - UX team creates Mockup Slides (Google Slides)
   - These are shared with the development team for review

2. **Planning Phase**
   - Developers receive the spec and mockups
   - A Breakdown Sheet (Google Sheet) is created, decomposing the feature into user stories and tasks
   - Spike Documents (Google Docs) may be created to assess feasibility of uncertain areas
   - The breakdown is imported into Jira for grooming and story pointing

3. **Sprint Preparation Phase**
   - Stories are moved into a sprint
   - Supporting documents are prepared:
     - Performance Analysis Document
     - Security Review Document
     - Feature Implementation Plan

4. **Implementation Phase**
   - For each user story, a Design Document is created detailing technical changes
   - The design doc goes through a review cycle (draft → review → feedback → revision → approval)
   - Once approved, implementation begins
   - Completed work moves to the tester's queue and deployment pipeline

### 2.2 How AI Agents Participate Today

AI agents (Kiro) currently assist at every stage:

| Stage | Agent Action | Tool Used |
|-------|-------------|-----------|
| Spec creation | Drafts spec content for PO | Google Docs MCP |
| Mockup support | Assists UX with content/structure | Google Slides MCP |
| Feature breakdown | Reads spec, creates breakdown rows | Google Sheets MCP |
| Spike analysis | Researches feasibility, writes findings | Google Docs MCP |
| Sprint docs | Generates performance/security/implementation docs | Google Docs MCP |
| Design docs | Reads Jira story, analyzes codebase, writes technical design | Google Docs MCP |
| Implementation | Reads design doc, implements code changes | IDE/CLI |

### 2.3 The Interaction Pattern

```
Agent receives task
    → Determines document type needed
    → Calls format-specific MCP API (Docs/Sheets/Slides)
    → Converts structured knowledge into format-specific markup
    → Writes to Google Workspace

Later, agent needs context
    → Calls format-specific MCP API to read
    → Receives raw formatted text/cells/slides
    → Parses and reconstructs structured understanding
    → Proceeds with task
```

---

## 3. Core Problems

### 3.1 Format Conversion Overhead

**Problem**: The agent's internal representation of information is structured (objects, relationships, hierarchies). Every time it writes to Google Workspace, it must convert this structured knowledge into format-specific markup. Every time it reads, it must reverse-engineer structure from formatted text.

**Impact**:
- Agent spends tokens and compute on formatting rather than reasoning
- Information loss during conversion (structure → text → structure)
- Different APIs for Docs vs Sheets vs Slides, each with their own quirks
- Error-prone: formatting issues, API rate limits, authentication failures

**Example**:
When an agent creates a breakdown, it internally knows:
```json
{
  "story": "Login API",
  "tasks": ["DB schema", "Auth endpoint", "Token management"],
  "estimate": "5 points",
  "dependencies": ["User service"]
}
```

But it must convert this to: "Write 'Login API' in cell A2, 'DB schema' in B2, '5' in C2..." — and later reverse this process to read it back.

### 3.2 No Relationships Between Documents

**Problem**: A spec document, its breakdown sheet, design docs, and Jira stories are all separate files with no programmatic connection. The only link is a human's mental model or a manually pasted URL.

**Impact**:
- Agent cannot traverse from a design doc to its parent spec without being told
- No way to query "show me all documents related to the Login feature"
- Impact analysis is impossible — changing a spec requirement doesn't propagate awareness to related design docs or tasks
- Cross-referencing requires opening multiple documents and manually correlating content

### 3.3 Redundant Context Reconstruction

**Problem**: Every time an agent needs context from a previously created document, it must re-read the entire document, parse the formatted text, and reconstruct its understanding. This is equivalent to a human re-reading a report they wrote yesterday.

**Impact**:
- Wasted tokens on re-reading content the agent itself created
- Context window pollution — large documents consume significant context
- Slow retrieval — API calls to Google Workspace add latency
- No selective retrieval — agent reads the whole doc even if it only needs one section

### 3.4 No Unified Search

**Problem**: Searching across documents requires querying each Google Workspace file type separately. There is no unified search that spans specs, sheets, slides, and docs.

**Impact**:
- Agent cannot efficiently answer "what decisions were made about authentication across all documents?"
- Manual search across multiple files and formats
- No metadata-based queries (e.g., "all design docs in review status for sprint 24")

### 3.5 No Version Awareness

**Problem**: Google Workspace has version history, but it's not exposed in a way that agents can efficiently query. An agent cannot ask "what changed in this spec since I last read it?"

**Impact**:
- Agent re-reads entire documents even when only minor changes occurred
- No diff-based updates — agent cannot process only what's new
- No audit trail of agent-made changes vs human-made changes

### 3.6 Template Inconsistency

**Problem**: Without enforced templates, agents produce documents with varying structures. A design doc created on Monday might have different sections than one created on Friday, depending on the prompt and context.

**Impact**:
- Inconsistent documentation across the team
- Reviewers must adapt to different structures each time
- Agents cannot reliably find specific sections in documents they didn't create
- No standardization across squads or teams

### 3.7 Multi-Format Management Burden

**Problem**: The team must manage files across Google Docs, Sheets, Slides, and Jira — each with its own sharing, permissions, folder structure, and search.

**Impact**:
- Documents get lost across different platforms
- No single source of truth for a feature's documentation
- Onboarding new team members requires explaining where everything lives
- No unified view of a feature's documentation status

---

## 4. The Fundamental Mismatch

The root cause of all these problems is a fundamental mismatch:

> **AI agents think in structured data and relationships. Current tools store formatted text in isolated files.**

The agent's natural output is:
```
Node: { type: "requirement", text: "User can login via email", priority: "high" }
Edge: { from: "Login Feature", to: "Login API Task", relation: "breaks_down_to" }
```

But it's forced to produce:
```
"## Requirements\n\n- User can login via email (Priority: High)\n\n"
```

And later forced to parse that text back into structured understanding.

**This is like forcing a database to store everything as Word documents and then parsing them back into tables every time you need to query.**

---

## 5. Who Is Affected

| Stakeholder | Pain Point |
|-------------|-----------|
| **Developers** | Manage documents across multiple platforms; manually link related docs; inconsistent templates |
| **AI Agents** | Format conversion overhead; no efficient retrieval; no relationship traversal; context reconstruction waste |
| **Tech Leads** | No unified view of feature documentation status; inconsistent review processes |
| **Product Owners** | Spec changes don't propagate awareness to downstream docs |
| **Testers** | Must hunt for relevant specs and design docs across platforms |
| **New Team Members** | No single place to find all documentation for a feature |

---

## 6. Scale of the Problem

For a typical team of ~50 people working on multiple features per sprint:

- **Documents per feature**: 5-10 (spec, breakdown, spike, design docs per story, performance, security, implementation plan)
- **Features per sprint**: 3-5 per team
- **Agent interactions per document**: 3-5 (create, read for breakdown, read for design, read for implementation, update)
- **Format conversions per sprint**: 50-250 round trips through format-specific APIs
- **Context tokens wasted on re-reading**: Thousands per document, per read

This overhead compounds across sprints and teams.

---

## 7. Desired Outcome

A system where:

1. Agents write structured data once, and it renders as docs/sheets/slides for humans
2. Agents retrieve structured data directly — no parsing, no format conversion
3. All documents for a feature live in one place with clear relationships
4. Templates enforce consistency across all document types
5. Search spans all content types with metadata filtering
6. Version history enables incremental updates rather than full re-reads
7. The entire team can view, edit, and comment on documents in a familiar interface
8. The system is self-hosted, fast, and has no external AI dependencies — agents connect via clean APIs

---

## 8. Success Metrics

| Metric | Current State | Target State |
|--------|--------------|-------------|
| Agent document creation time | Multiple API calls + format conversion | Single API call with structured data |
| Agent context retrieval | Full document read + parse | Targeted query, structured response |
| Cross-document discovery | Manual URL sharing | Automatic via feature folders + search |
| Template compliance | Inconsistent | 100% — enforced by template system |
| Document discoverability | Scattered across platforms | Single platform, full-text + metadata search |
| Onboarding time for new members | Hours finding docs across platforms | Minutes — everything in one hierarchy |
