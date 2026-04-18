# 11 — Authentication

## 1. Overview

AgentDocs has two types of authenticated clients:

1. **Human users** — Team members who access the web UI. Authenticated via email/password with JWT tokens.
2. **Agent (Kiro)** — A single AI agent identity that accesses the GraphQL API. Authenticated via a static API key.

There is no role-based access control (RBAC) in the first iteration. All authenticated users have full read/write access to all resources within their organization.

---

## 2. Human User Authentication

### 2.1 Registration

New users are created via the API (no self-registration UI in the first iteration — an admin or the seed script creates users).

```graphql
mutation {
  createUser(input: {
    orgId: "org-1"
    email: "ravi@example.com"
    name: "Ravi"
    password: "securepassword123"
  }) {
    id
    email
    name
  }
}
```

**Password handling:**
- Password is hashed using `bcrypt` with a salt rounds of 12
- Plain text password is never stored or logged
- Minimum password length: 8 characters

### 2.2 Login

```
POST /auth/login
Content-Type: application/json

{
  "email": "ravi@example.com",
  "password": "securepassword123"
}
```

**Response (success):**
```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": "user-123",
    "name": "Ravi",
    "email": "ravi@example.com",
    "orgId": "org-1"
  }
}
```

**Response (failure):**
```json
{
  "statusCode": 401,
  "message": "Invalid email or password"
}
```

### 2.3 JWT Token

| Field | Value |
|-------|-------|
| Algorithm | HS256 |
| Secret | `JWT_SECRET` environment variable |
| Expiry | 24 hours |
| Payload | `{ sub: userId, orgId: orgId, email: email, iat: timestamp, exp: timestamp }` |

### 2.4 Token Usage

All GraphQL requests from the web frontend include the JWT in the Authorization header:

```
POST /graphql
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...
Content-Type: application/json

{
  "query": "{ me { id, name } }"
}
```

### 2.5 Token Refresh

In the first iteration, there is no refresh token mechanism. When the JWT expires (after 24 hours), the user must log in again. The frontend detects 401 responses and redirects to the login page.

A future enhancement could add refresh tokens for seamless session extension.

### 2.6 Logout

Logout is client-side only — the frontend deletes the stored JWT. Since JWTs are stateless, there is no server-side session to invalidate.

For the first iteration, this is acceptable. A future enhancement could add a token blacklist for immediate invalidation.

---

## 3. Agent Authentication

### 3.1 API Key

The Kiro agent authenticates using a static API key passed in a custom header:

```
POST /graphql
X-API-Key: agentdocs_kiro_ak_xxxxxxxxxxxxxxxxxxxx
Content-Type: application/json

{
  "query": "{ templates(orgId: \"org-1\") { id, name } }"
}
```

### 3.2 API Key Storage

- The API key is stored in the `User` table on the Kiro agent user record (`apiKey` field)
- The key is hashed in the database (bcrypt) — the plain text key is only shown once during setup
- The key is configured as an environment variable `AGENT_API_KEY` for the agent to use

### 3.3 Agent User Record

The seed script creates a special agent user:

```json
{
  "email": "kiro@agentdocs.local",
  "name": "Kiro",
  "isAgent": true,
  "apiKey": "agentdocs_kiro_ak_xxxxxxxxxxxxxxxxxxxx",
  "orgId": "org-1"
}
```

All agent actions (document creation, updates, comments) are attributed to this user. The `isAgent: true` flag allows the UI to display agent-created content differently (e.g., "Created by Kiro 🤖").

### 3.4 Multiple Agent Keys (Future)

In the first iteration, there is one agent identity (Kiro) with one API key. A future enhancement could support multiple agent identities with separate keys, enabling:
- Different agents for different tasks (spec agent, design agent, review agent)
- Per-agent audit trails
- Per-agent rate limits

---

## 4. Auth Guard Implementation

### 4.1 NestJS Guard

The auth guard runs on every GraphQL request and determines the authenticated user:

```typescript
// Pseudocode for AuthGuard
@Injectable()
export class AuthGuard implements CanActivate {
  canActivate(context: ExecutionContext): boolean {
    const request = getRequest(context);

    // 1. Check for API key (agent auth)
    const apiKey = request.headers['x-api-key'];
    if (apiKey) {
      const agentUser = validateApiKey(apiKey);
      if (agentUser) {
        request.user = agentUser;
        return true;
      }
      throw new UnauthorizedException('Invalid API key');
    }

    // 2. Check for JWT (human auth)
    const token = extractBearerToken(request.headers.authorization);
    if (token) {
      const payload = verifyJwt(token);
      if (payload) {
        request.user = findUserById(payload.sub);
        return true;
      }
      throw new UnauthorizedException('Invalid or expired token');
    }

    // 3. No auth provided
    throw new UnauthorizedException('Authentication required');
  }
}
```

### 4.2 Public Endpoints

The following endpoints do not require authentication:
- `POST /auth/login` — Login endpoint
- `GET /health` — Health check

All GraphQL operations require authentication.

---

## 5. User Management

### 5.1 User Model

| Field | Type | Description |
|-------|------|-------------|
| `id` | UUID | Primary key |
| `orgId` | UUID | Organization the user belongs to |
| `email` | String | Unique email address |
| `name` | String | Display name |
| `password` | String | Bcrypt-hashed password |
| `isAgent` | Boolean | True for agent users (Kiro) |
| `apiKey` | String (nullable) | Hashed API key (for agent users) |

### 5.2 User Operations

```graphql
# Get current user
query { me { id, name, email, isAgent } }

# List users in org
query { users(orgId: "org-1") { id, name, email, isAgent } }

# Create user (admin action)
mutation {
  createUser(input: {
    orgId: "org-1"
    email: "priya@example.com"
    name: "Priya"
    password: "securepassword"
  }) { id, name }
}
```

### 5.3 User Display in UI

- Human users: Display name + avatar (initials-based)
- Agent user: "Kiro 🤖" with a distinct visual indicator
- All document creators, comment authors, and version changers show the user's name

---

## 6. Security Considerations

### 6.1 Password Security

- Bcrypt with 12 salt rounds
- Minimum 8 characters enforced at API level
- No password in API responses (excluded from GraphQL User type)
- No password in logs

### 6.2 JWT Security

- Secret key stored in environment variable, never in code
- Short-lived tokens (24 hours)
- Tokens are not stored server-side (stateless)
- HTTPS recommended for production (not enforced on localhost)

### 6.3 API Key Security

- Key shown only once during creation/setup
- Stored hashed in database
- Transmitted via custom header (not in URL)
- Single key per agent identity

### 6.4 Input Validation

- All inputs validated via `class-validator` decorators
- Email format validation
- SQL injection prevented by Prisma's parameterized queries
- XSS prevention via content sanitization in rich text

### 6.5 CORS

For localhost development:
```typescript
app.enableCors({
  origin: 'http://localhost:3000', // Next.js frontend
  credentials: true,
});
```

---

## 7. Seed Script

The initial setup script creates:

1. **Default Organization**: "AgentDocs"
2. **Admin User**: First human user with provided credentials
3. **Agent User**: Kiro with generated API key
4. **Sample Templates**: Pre-built templates from the template library

```bash
# Run seed
pnpm --filter api prisma db seed

# Output:
# ✅ Organization "AgentDocs" created (id: org-xxx)
# ✅ Admin user created (email: admin@agentdocs.local)
# ✅ Agent user "Kiro" created
# ✅ API Key: agentdocs_kiro_ak_xxxxxxxxxxxxxxxxxxxx (save this!)
# ✅ 10 templates seeded
```

The API key is displayed once and must be saved by the administrator. It's used to configure the agent's connection to AgentDocs.
