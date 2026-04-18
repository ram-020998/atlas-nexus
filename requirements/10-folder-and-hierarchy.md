# 10 — Folder and Hierarchy Management

## 1. Overview

AgentDocs organizes content in a four-level hierarchy:

```
Organization → Team → Feature → Folder(s) → Document(s)
```

This maps directly to how software teams work:
- An **Organization** is the company or department
- A **Team** is a development team (e.g., "Auth Team", "Payments Team")
- A **Feature** is a feature or epic the team is working on (e.g., "Login Feature", "Payment Gateway")
- **Folders** provide optional sub-grouping within a feature (e.g., "Design Docs", "Sprint 24")
- **Documents** are the actual content (specs, breakdowns, design docs, etc.)

---

## 2. Organization

### 2.1 Model

| Field | Type | Description |
|-------|------|-------------|
| `id` | UUID | Primary key |
| `name` | String | Organization name |
| `description` | String (optional) | Description |
| `settings` | JSONB | Org-wide settings (future: default templates, branding) |

### 2.2 Operations

```graphql
# Create (typically done once during setup)
mutation { createOrganization(input: { name: "Acme Corp" }) { id } }

# Update
mutation { updateOrganization(id: "org-1", input: { name: "Acme Engineering" }) { id } }

# Read
query { organization(id: "org-1") { id, name, teams { id, name } } }
query { organizations { id, name } }
```

### 2.3 Constraints

- In the first iteration, a single organization is expected per deployment
- All users belong to one organization
- Organization deletion cascades to all teams, features, folders, and documents

---

## 3. Team

### 3.1 Model

| Field | Type | Description |
|-------|------|-------------|
| `id` | UUID | Primary key |
| `orgId` | UUID | Parent organization |
| `name` | String | Team name (unique within org) |
| `description` | String (optional) | Team description |

### 3.2 Operations

```graphql
# Create
mutation {
  createTeam(input: {
    orgId: "org-1"
    name: "Auth Team"
    description: "Handles authentication and authorization"
  }) { id, name }
}

# Update
mutation { updateTeam(id: "team-1", input: { name: "Authentication Team" }) { id } }

# Delete (cascades to features, folders, documents)
mutation { deleteTeam(id: "team-1") }

# List teams
query { teams(orgId: "org-1") { id, name, description, features { id, name } } }

# Get team detail
query {
  team(id: "team-1") {
    id
    name
    description
    features { id, name, status, documentCount }
    members { user { id, name, email }, role }
  }
}
```

### 3.3 Team Members

Teams have members with roles. In the first iteration, roles are informational only (no RBAC enforcement).

```graphql
# Add member
mutation {
  addTeamMember(input: { teamId: "team-1", userId: "user-1", role: "lead" }) {
    id
    user { name }
    role
  }
}

# Remove member
mutation { removeTeamMember(teamId: "team-1", userId: "user-1") }
```

Roles: `"lead"`, `"member"` (default)

### 3.4 Constraints

- Team name must be unique within an organization
- Deleting a team cascades to all features, folders, and documents under it
- A user can be a member of multiple teams

---

## 4. Feature

### 4.1 Model

| Field | Type | Description |
|-------|------|-------------|
| `id` | UUID | Primary key |
| `teamId` | UUID | Parent team |
| `name` | String | Feature name (unique within team) |
| `description` | String (optional) | Feature description |
| `status` | Enum | "active", "completed", "archived" |

### 4.2 Operations

```graphql
# Create
mutation {
  createFeature(input: {
    teamId: "team-1"
    name: "Login Feature"
    description: "User authentication via email/password and OAuth"
  }) { id, name }
}

# Update
mutation {
  updateFeature(id: "feat-1", input: {
    status: completed
    description: "Completed in Sprint 24"
  }) { id, status }
}

# Delete (cascades to folders and documents)
mutation { deleteFeature(id: "feat-1") }

# List features for a team
query {
  features(teamId: "team-1", status: active) {
    id
    name
    description
    status
    documentCount
    createdAt
  }
}

# Get feature detail with folder tree
query {
  feature(id: "feat-1") {
    id
    name
    status
    team { name }
    folders {
      id
      name
      order
      children { id, name }
      documents { id, title, type, status }
    }
  }
}
```

### 4.3 Feature as the Primary Grouping Unit

Features are the primary way documents are organized. When an agent creates a document, it places it in a folder within a feature. When a user browses documentation, they navigate by feature.

**Key design decision**: Features replace the concept of "workspaces" or "projects". Every document belongs to exactly one feature (via its folder). This ensures all documentation for a feature is co-located.

### 4.4 Auto-Created Folders

When a feature is created, the system automatically creates a root folder with the same name. This ensures there's always at least one folder to place documents in.

```
Feature: "Login Feature"
  └── Folder: "Login Feature" (auto-created root folder)
```

Users and agents can create additional folders within the feature.

### 4.5 Constraints

- Feature name must be unique within a team
- Deleting a feature cascades to all folders and documents
- Features can be archived (hidden from default views but not deleted)

---

## 5. Folder

### 5.1 Model

| Field | Type | Description |
|-------|------|-------------|
| `id` | UUID | Primary key |
| `featureId` | UUID | Parent feature |
| `parentId` | UUID (nullable) | Parent folder (null = root-level folder in the feature) |
| `name` | String | Folder name (unique within parent) |
| `order` | Int | Display order among siblings |

### 5.2 Operations

```graphql
# Create a subfolder
mutation {
  createFolder(input: {
    featureId: "feat-1"
    parentId: "folder-root"
    name: "Design Documents"
    order: 1
  }) { id, name }
}

# Rename
mutation { updateFolder(id: "folder-1", input: { name: "Technical Designs" }) { id } }

# Move folder (change parent)
mutation { updateFolder(id: "folder-1", input: { parentId: "folder-new-parent" }) { id } }

# Reorder
mutation { updateFolder(id: "folder-1", input: { order: 3 }) { id } }

# Delete (cascades to child folders and documents)
mutation { deleteFolder(id: "folder-1") }

# List folders in a feature (root level)
query { folders(featureId: "feat-1", parentId: null) { id, name, order, children { id, name } } }

# List folders under a parent
query { folders(featureId: "feat-1", parentId: "folder-root") { id, name, order } }
```

### 5.3 Folder Tree Structure

Folders support unlimited nesting via the self-referencing `parentId`:

```
Feature: Login Feature
├── 📁 Specifications
│   ├── 📄 Login Feature Spec (doc)
│   └── 📄 OAuth Integration Spec (doc)
├── 📁 Breakdown
│   └── 📊 Feature Breakdown (sheet)
├── 📁 Design Documents
│   ├── 📄 Login API Design (doc)
│   ├── 📄 OAuth Flow Design (doc)
│   └── 📄 Token Management Design (doc)
├── 📁 Reviews
│   ├── 📄 Performance Analysis (doc)
│   └── 📄 Security Review (doc)
├── 📁 Presentations
│   └── 🎞️ Login Feature Mockup (slides)
└── 📁 Spikes
    └── 📄 OAuth Provider Comparison (doc)
```

### 5.4 Constraints

- Folder name must be unique within its parent (same feature + same parent)
- Deleting a folder cascades to all child folders and documents
- Moving a folder to a different feature is not supported (delete and recreate)
- Maximum nesting depth: 5 levels (enforced in the API to prevent deeply nested structures)

---

## 6. Sidebar Navigation

The sidebar renders the full hierarchy as a collapsible tree:

```
┌──────────────────────────┐
│  🏢 Acme Engineering     │
│                           │
│  Teams                    │
│  ├─ 👥 Auth Team         │
│  │  ├─ 🔷 Login Feature  │
│  │  │  ├─ 📁 Specs       │
│  │  │  │  ├─ 📄 Spec     │
│  │  │  │  └─ 📄 OAuth    │
│  │  │  ├─ 📁 Design      │
│  │  │  │  ├─ 📄 Login API│
│  │  │  │  └─ 📄 OAuth    │
│  │  │  └─ 📁 Reviews     │
│  │  │     └─ 📄 Security │
│  │  └─ 🔷 MFA Feature    │
│  │     └─ ...             │
│  └─ 👥 Payments Team     │
│     └─ ...                │
│                           │
│  📋 Templates             │
│  ├─ Spec Document         │
│  ├─ Design Document       │
│  ├─ Feature Breakdown     │
│  └─ + New Template        │
│                           │
│  ⚙️ Settings              │
└──────────────────────────┘
```

### 6.1 Sidebar Behavior

- **Lazy loading**: Team contents load when expanded, not on initial page load
- **Expand/collapse**: Each level is independently expandable
- **Active indicator**: Currently viewed document/folder is highlighted
- **Context menu** (right-click): New folder, new document, rename, delete
- **Drag and drop** (future): Reorder folders and move documents between folders
- **Collapsible**: Entire sidebar can be collapsed to icons for more content space

### 6.2 Sidebar Data Fetching

```graphql
# Initial load: just teams
query { teams(orgId: "org-1") { id, name } }

# On team expand: load features
query { features(teamId: "team-1") { id, name, status } }

# On feature expand: load folder tree with documents
query {
  feature(id: "feat-1") {
    folders {
      id, name, order, parentId
      documents { id, title, type, status }
      children {
        id, name, order
        documents { id, title, type, status }
        children {
          id, name, order
          documents { id, title, type, status }
        }
      }
    }
  }
}
```

---

## 7. Document Type Icons

Documents are visually distinguished by type:

| Type | Icon | Color |
|------|------|-------|
| `doc` | 📄 | Blue |
| `sheet` | 📊 | Green |
| `slides` | 🎞️ | Orange |

Status is shown as a small colored dot or badge next to the icon.
