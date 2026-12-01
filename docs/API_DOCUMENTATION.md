# ClientFlow API Documentation

| Document field | Value |
|---|---|
| Product | ClientFlow |
| Document | API Documentation |
| Version | 1.0 |
| Status | API design baseline, pending implementation validation |
| API style | REST over HTTPS, JSON |
| API base path | `/api/v1` |
| Authentication | Better Auth |
| Backend | Node.js, Express.js, TypeScript |
| Database | PostgreSQL |
| Related documents | [SRS](./SRS.md), [Architecture](./ARCHITECTURE.md), [Database Design](./DATABASE_DESIGN.md) |

---

## 1. Purpose and scope

This document defines the planned HTTP API contract for ClientFlow. It describes route conventions, authentication, workspace identification, authorization, request and response formats, validation, error handling, endpoint inventory, security requirements and API testing expectations.

The API supports the approved ClientFlow scope for freelancers and small digital agencies. It is designed for the Next.js web application and may support future approved clients without changing the core business rules.

This is a design document. Routes and payloads described here are planned contracts, not claims that the endpoints have already been implemented.

### 1.1 Design principles

1. All business API routes are versioned under `/api/v1`.
2. Authentication and session management are handled by Better Auth under `/api/auth/*`.
3. Workspace-owned resources are addressed through an explicit workspace ID in the URL.
4. The backend derives the acting user from the authenticated session. A client-supplied user ID is never trusted for identity.
5. Every workspace request is checked for active membership, role permissions and resource-level access.
6. Tenant boundaries are enforced in application queries and supported by database constraints and PostgreSQL Row-Level Security.
7. Financial calculations are performed by the backend using decimal-safe arithmetic.
8. Important multi-step operations are atomic and safe against accidental duplicate execution.
9. Historical financial documents and audit records are retained according to the database design.
10. Private files are accessed through short-lived authorized upload and download flows.

### 1.2 Related requirements

The API must satisfy the functional requirements FR-001 to FR-090, non-functional requirements NFR-001 to NFR-016 and business rules BR-001 to BR-027 in the approved SRS. Endpoint-level traceability is provided in Section 16.

---

## 2. API architecture

### 2.1 Route groups

| Route group | Purpose |
|---|---|
| `/api/auth/*` | Better Auth sign-up, sign-in, sign-out, session and account operations |
| `/api/v1/*` | ClientFlow business API |
| `/api/v1/workspaces/:workspaceId/*` | Workspace-scoped business resources |
| `/api/v1/notifications/*` | Notifications for the authenticated user across their workspaces |
| `/api/v1/invitations/accept` | Authenticated invitation acceptance |
| `/api/v1/public/*` | Narrowly scoped public actions protected by dedicated tokens |

Better Auth owns its authentication route contract. ClientFlow must mount the Better Auth Express handler using the integration instructions for the exact installed Better Auth version. Do not create duplicate custom sign-in or session endpoints that conflict with Better Auth.

### 2.2 Base URLs

The deployment URLs have not yet been selected. The following are configuration placeholders, not live addresses.

| Environment | Base URL |
|---|---|
| Local development | `http://localhost:<backend-port>` |
| Production | `https://<configured-api-domain>` |

The frontend must use an environment variable for the API origin. Production traffic must use HTTPS.

### 2.3 HTTP methods

| Method | Intended use |
|---|---|
| GET | Retrieve a resource or collection |
| POST | Create a resource or execute a named business action |
| PATCH | Partially update an editable resource |
| PUT | Replace a resource only where full replacement is explicitly defined |
| DELETE | Remove a resource where deletion is permitted, usually by soft deletion |

Business actions that change state should use explicit action routes such as `/send`, `/accept`, `/reverse`, `/mark-paid` or `/archive`. They must not be disguised as ordinary reads.

---

## 3. Workspace identification and tenant security

### 3.1 Workspace ID in the URL

All workspace-specific routes use this pattern:

```text
/api/v1/workspaces/:workspaceId/<resource>
```

Examples:

```http
GET    /api/v1/workspaces/{workspaceId}/clients
POST   /api/v1/workspaces/{workspaceId}/projects
GET    /api/v1/workspaces/{workspaceId}/invoices/{invoiceId}
POST   /api/v1/workspaces/{workspaceId}/invoices/{invoiceId}/payments
```

The `workspaceId` identifies the requested tenant context. It is not an authorization credential.

### 3.2 Required request checks

For every workspace-scoped request, the backend must:

1. Validate the Better Auth session.
2. Resolve the authenticated user from the session.
3. Validate that the workspace exists and is available.
4. Find the user's membership for that workspace.
5. Require the membership to be active.
6. Check the required role permission.
7. Load and mutate resources using the validated workspace context.
8. Ensure every related resource belongs to the same workspace.
9. Apply database-level tenant protections where configured.

A missing or inactive membership must not be treated as an ordinary empty result. The API should return a consistent authorization response without revealing whether another tenant's private resource exists.

### 3.3 Tenant isolation requirements

- Every tenant-owned database record must be scoped by `workspaceId`.
- Queries must include the validated workspace ID. Do not fetch by resource ID alone and assume it is safe.
- Relationships between tenant-owned records must be checked for workspace consistency.
- Composite tenant-aware foreign keys and PostgreSQL RLS provide additional protection.
- RLS context must be set transaction-locally for the active workspace. The application database role must not bypass RLS.
- Background jobs must establish an explicit workspace context before accessing tenant data.
- Cross-workspace resource IDs must never be accepted as valid related resources.

### 3.4 User-level routes

Routes that operate on the authenticated user's account or cross-workspace notification inbox may omit a workspace ID. The backend must still scope the result to the authenticated user and their memberships.

---

## 4. Authentication and session handling

### 4.1 Authentication provider

Better Auth is the planned authentication provider. The backend must expose the Better Auth handler under:

```text
/api/auth/*
```

The exact handler setup, available operations, request schemas and response shapes must follow the installed Better Auth version and generated schema. This document intentionally does not invent provider-owned authentication endpoints.

### 4.2 Session requirements

- The frontend must use the supported Better Auth client integration.
- Production session cookies must be `HttpOnly`, `Secure` and configured with an appropriate `SameSite` policy.
- CORS must allow only configured frontend origins.
- Credentialed requests must use an explicit origin allowlist. Wildcard origins must not be combined with credentials.
- Apply the CSRF protections required by the chosen Better Auth configuration and deployment topology.
- Do not store session tokens in browser local storage.
- Sign-out must invalidate the server-side session according to Better Auth behaviour.
- Sensitive account operations must follow Better Auth's supported verification and re-authentication rules.

### 4.3 Authentication outcomes

| Condition | Expected result |
|---|---|
| No valid session | `401 UNAUTHENTICATED` |
| Expired or invalid session | `401 UNAUTHENTICATED` |
| Authenticated user without active workspace membership | `403 WORKSPACE_ACCESS_DENIED` |
| Authenticated user without required permission | `403 INSUFFICIENT_PERMISSION` |

---

## 5. Authorization and roles

### 5.1 Workspace roles

ClientFlow uses the following workspace roles:

- `OWNER`
- `ADMIN`
- `PROJECT_MANAGER`
- `ACCOUNTANT`
- `TEAM_MEMBER`

The approved SRS role matrix is the source of truth. The following summary is a baseline for API authorization. Resource ownership, assignment and workspace settings may impose additional restrictions.

| Capability | OWNER | ADMIN | PROJECT_MANAGER | ACCOUNTANT | TEAM_MEMBER |
|---|---|---|---|---|---|
| Manage workspace settings | Full | Restricted | No | No | No |
| Manage members and invitations | Full | Restricted | No | No | No |
| Manage clients | Yes | Yes | As permitted | View | Relevant records |
| Manage services | Yes | Yes | View | View | View |
| Manage projects | Yes | Yes | Yes | View | Assigned/relevant |
| Manage tasks | Yes | Yes | Yes | View | Assigned tasks |
| Manage quotations | Yes | Yes | As permitted | Yes | No |
| Manage invoices | Yes | Yes | No | Yes | No |
| Record or reverse payments | Yes | Yes | No | Yes | No |
| Manage expenses | Yes | Yes | No | Yes | No |
| View financial reports | Yes | Yes | Restricted | Yes | No |
| View audit logs | Yes | As permitted | No | No | No |

### 5.2 Enforcement

- Authorization must be enforced by backend middleware and service-layer checks.
- Hiding a button or route in the frontend is not authorization.
- Check permission for each operation, not merely for the module.
- Check project membership and task assignment where relevant.
- An ADMIN may have restrictions that protect OWNER-only operations, including ownership transfer and removal or demotion of the last active OWNER.
- The last active OWNER cannot be removed or demoted.
- A TEAM_MEMBER must not gain access to financial records merely because they belong to a workspace.
- Denied actions must not partially modify data.

A centralized permission map should be maintained in the backend and tested against the SRS matrix.

---

## 6. Request and response conventions

### 6.1 Content type

JSON request bodies use:

```http
Content-Type: application/json
Accept: application/json
```

Binary file content is uploaded directly to the configured object-storage provider using a short-lived signed upload URL, not as a JSON body to the business API.

### 6.2 Naming

- JSON property names use `camelCase`.
- URL path segments use lowercase plural resource names where practical.
- IDs are opaque to API consumers. Application-generated entity IDs are UUIDs. Better Auth identifiers may be strings and must follow the generated auth schema.
- Clients must not assume all identifiers have the same format.

### 6.3 Dates and times

- Timestamps are returned as ISO 8601 UTC strings, for example `2026-12-01T10:30:00.000Z`.
- Calendar-only values such as project start dates and due dates use `YYYY-MM-DD`.
- The API must not convert a calendar-only date into a UTC timestamp.
- Workspace timezone is used for business presentation and date-based calculations such as invoice overdue status.
- The server stores timestamps in UTC.

### 6.4 Money and decimal values

Money and other precision-sensitive decimal values are serialized as strings to avoid floating-point precision loss.

Example:

```json
{
  "quantity": "2.000",
  "unitPrice": "12500.00",
  "subtotal": "25000.00",
  "currency": "LKR"
}
```

Rules:

- The API accepts decimal strings for money inputs.
- The backend validates scale, precision, non-negative values and permitted ranges.
- The backend calculates line totals, tax, discounts, document totals and balances.
- The frontend must not be treated as the source of truth for financial calculations.
- Currency is a workspace-configured ISO currency code, with LKR as the default.
- Currency conversion is outside the initial release.
- Historical quotation and invoice line items retain their own description, quantity, unit price and applicable currency snapshots.

### 6.5 Standard success envelope

For single-resource responses:

```json
{
  "data": {
    "id": "resource-uuid",
    "name": "Example"
  },
  "meta": {
    "requestId": "request-id"
  }
}
```

For collection responses:

```json
{
  "data": [],
  "meta": {
    "requestId": "request-id",
    "pagination": {
      "page": 1,
      "pageSize": 20,
      "totalItems": 0,
      "totalPages": 0
    }
  }
}
```

The response envelope is the planned ClientFlow convention. Better Auth-owned responses are not wrapped or modified unless the provider integration explicitly supports that behaviour.

### 6.6 Pagination

List endpoints support the following query parameters where applicable:

| Parameter | Type | Default | Description |
|---|---|---:|---|
| `page` | Integer | 1 | One-based page number |
| `pageSize` | Integer | 20 | Number of records, with a maximum of 100 |
| `sortBy` | String | Resource default | Allowlisted sort field |
| `sortOrder` | `asc` or `desc` | `desc` | Sort direction |
| `search` | String | None | Resource-specific search term |

Invalid pagination values must return a validation error. Sort fields must be allowlisted to prevent arbitrary query construction.

### 6.7 Filtering

List routes may expose documented filters such as `status`, `clientId`, `projectId`, `assigneeMembershipId`, `fromDate` and `toDate`. Each endpoint must document its supported filters. Unknown filters must not silently change query behaviour.

---

## 7. Error handling

### 7.1 Error envelope

All ClientFlow API errors use a consistent structure:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "The request contains invalid fields.",
    "details": [
      {
        "field": "email",
        "code": "INVALID_FORMAT",
        "message": "Enter a valid email address."
      }
    ],
    "requestId": "request-id"
  }
}
```

Error details must not expose stack traces, SQL statements, secrets, session data, internal storage paths or sensitive information from another workspace.

### 7.2 HTTP status codes

| Status | Meaning | Typical use |
|---:|---|---|
| 200 | OK | Successful read or update |
| 201 | Created | Resource created |
| 202 | Accepted | Asynchronous operation accepted |
| 204 | No Content | Successful operation with no response body |
| 400 | Bad Request | Malformed request or invalid action |
| 401 | Unauthorized | Missing or invalid session |
| 403 | Forbidden | Permission or workspace access denied |
| 404 | Not Found | Resource unavailable in the active context |
| 409 | Conflict | State conflict, duplicate operation or uniqueness conflict |
| 410 | Gone | Expired or no-longer-valid public token |
| 422 | Unprocessable Entity | Valid JSON with business-rule or field validation failure |
| 429 | Too Many Requests | Rate limit exceeded |
| 500 | Internal Server Error | Unexpected server failure |
| 503 | Service Unavailable | Temporary dependency or service unavailability |

### 7.3 Standard error codes

The implementation should use stable machine-readable codes, including:

- `UNAUTHENTICATED`
- `WORKSPACE_ACCESS_DENIED`
- `INSUFFICIENT_PERMISSION`
- `RESOURCE_NOT_FOUND`
- `VALIDATION_ERROR`
- `BUSINESS_RULE_VIOLATION`
- `DUPLICATE_RESOURCE`
- `INVALID_STATE_TRANSITION`
- `IDEMPOTENCY_CONFLICT`
- `TOKEN_INVALID`
- `TOKEN_EXPIRED`
- `FILE_TYPE_NOT_ALLOWED`
- `FILE_SIZE_EXCEEDED`
- `RATE_LIMIT_EXCEEDED`
- `INTERNAL_ERROR`

---

## 8. API endpoint inventory

All routes in this section are relative to the API base path `/api/v1`, except Better Auth routes under `/api/auth/*`.

### 8.1 Workspace and membership

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/workspaces` | List workspaces available to the authenticated user |
| POST | `/workspaces` | Create a workspace and its initial OWNER membership |
| GET | `/workspaces/:workspaceId` | Get workspace details |
| PATCH | `/workspaces/:workspaceId` | Update permitted workspace settings |
| POST | `/workspaces/:workspaceId/archive` | Archive a workspace, subject to ownership rules |
| GET | `/workspaces/:workspaceId/members` | List workspace members |
| PATCH | `/workspaces/:workspaceId/members/:membershipId` | Update a member's role or status where permitted |
| DELETE | `/workspaces/:workspaceId/members/:membershipId` | Remove a member according to membership rules |
| POST | `/workspaces/:workspaceId/invitations` | Create and send a workspace invitation |
| GET | `/workspaces/:workspaceId/invitations` | List invitations |
| POST | `/workspaces/:workspaceId/invitations/:invitationId/resend` | Resend an eligible invitation |
| POST | `/workspaces/:workspaceId/invitations/:invitationId/revoke` | Revoke an invitation |
| POST | `/invitations/accept` | Accept an invitation using its token |

### 8.2 Clients and client notes

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/workspaces/:workspaceId/clients` | List and search clients |
| POST | `/workspaces/:workspaceId/clients` | Create a client |
| GET | `/workspaces/:workspaceId/clients/:clientId` | Get client details |
| PATCH | `/workspaces/:workspaceId/clients/:clientId` | Update a client |
| DELETE | `/workspaces/:workspaceId/clients/:clientId` | Soft-delete a client when permitted |
| GET | `/workspaces/:workspaceId/clients/:clientId/notes` | List client notes |
| POST | `/workspaces/:workspaceId/clients/:clientId/notes` | Create a client note |
| PATCH | `/workspaces/:workspaceId/clients/:clientId/notes/:noteId` | Update a note |
| DELETE | `/workspaces/:workspaceId/clients/:clientId/notes/:noteId` | Soft-delete a note |

### 8.3 Services

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/workspaces/:workspaceId/services` | List services |
| POST | `/workspaces/:workspaceId/services` | Create a service |
| GET | `/workspaces/:workspaceId/services/:serviceId` | Get service details |
| PATCH | `/workspaces/:workspaceId/services/:serviceId` | Update a service |
| DELETE | `/workspaces/:workspaceId/services/:serviceId` | Archive or deactivate a service |

### 8.4 Projects and project members

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/workspaces/:workspaceId/projects` | List and filter projects |
| POST | `/workspaces/:workspaceId/projects` | Create a project |
| GET | `/workspaces/:workspaceId/projects/:projectId` | Get project details |
| PATCH | `/workspaces/:workspaceId/projects/:projectId` | Update project details |
| POST | `/workspaces/:workspaceId/projects/:projectId/archive` | Archive a project |
| GET | `/workspaces/:workspaceId/projects/:projectId/members` | List project members |
| POST | `/workspaces/:workspaceId/projects/:projectId/members` | Assign an active workspace member |
| DELETE | `/workspaces/:workspaceId/projects/:projectId/members/:projectMemberId` | Remove project assignment |

### 8.5 Tasks and comments

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/workspaces/:workspaceId/tasks` | List tasks with supported filters |
| POST | `/workspaces/:workspaceId/projects/:projectId/tasks` | Create a task in a project |
| GET | `/workspaces/:workspaceId/tasks/:taskId` | Get task details |
| PATCH | `/workspaces/:workspaceId/tasks/:taskId` | Update task fields or status |
| DELETE | `/workspaces/:workspaceId/tasks/:taskId` | Delete a task where permitted |
| GET | `/workspaces/:workspaceId/tasks/:taskId/comments` | List task comments |
| POST | `/workspaces/:workspaceId/tasks/:taskId/comments` | Add a task comment |
| PATCH | `/workspaces/:workspaceId/tasks/:taskId/comments/:commentId` | Edit an eligible comment |
| DELETE | `/workspaces/:workspaceId/tasks/:taskId/comments/:commentId` | Soft-delete a comment |

A task assignee must be an active project member for the same project. The API must validate this when assigning or reassigning a task. Historical assignee references must be retained when a project member leaves.

### 8.6 Quotations and revisions

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/workspaces/:workspaceId/quotations` | List quotations |
| POST | `/workspaces/:workspaceId/quotations` | Create a quotation draft |
| GET | `/workspaces/:workspaceId/quotations/:quotationId` | Get quotation and current working content |
| PATCH | `/workspaces/:workspaceId/quotations/:quotationId` | Update editable quotation fields |
| POST | `/workspaces/:workspaceId/quotations/:quotationId/items` | Add a working quotation item |
| PATCH | `/workspaces/:workspaceId/quotations/:quotationId/items/:itemId` | Update a working item |
| DELETE | `/workspaces/:workspaceId/quotations/:quotationId/items/:itemId` | Remove a working item |
| POST | `/workspaces/:workspaceId/quotations/:quotationId/revisions` | Create a revision snapshot from current working content |
| GET | `/workspaces/:workspaceId/quotations/:quotationId/revisions` | List quotation revisions |
| GET | `/workspaces/:workspaceId/quotations/:quotationId/revisions/:revisionId` | Get an immutable revision snapshot |
| POST | `/workspaces/:workspaceId/quotations/:quotationId/revisions/:revisionId/send` | Send a revision for client review |
| POST | `/workspaces/:workspaceId/quotations/:quotationId/revisions/:revisionId/accept` | Record an authorized internal acceptance |
| POST | `/public/quotation-acceptances` | Accept a revision using its dedicated public token |

Working quotation content and revision snapshots have different purposes. A revision sent to a client must represent a stable snapshot. Later edits must not alter a previously sent or accepted revision.

The public acceptance route must accept only the dedicated token and the minimum required confirmation data. It must not grant general access to the quotation, workspace or other records.

### 8.7 Invoices and payments

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/workspaces/:workspaceId/invoices` | List invoices |
| POST | `/workspaces/:workspaceId/invoices` | Create an invoice draft |
| POST | `/workspaces/:workspaceId/invoices/from-quotation-revision` | Create an invoice from an accepted quotation revision |
| GET | `/workspaces/:workspaceId/invoices/:invoiceId` | Get invoice details and payment summary |
| PATCH | `/workspaces/:workspaceId/invoices/:invoiceId` | Update an editable draft |
| POST | `/workspaces/:workspaceId/invoices/:invoiceId/send` | Issue/send an invoice |
| POST | `/workspaces/:workspaceId/invoices/:invoiceId/cancel` | Cancel an eligible invoice |
| GET | `/workspaces/:workspaceId/invoices/:invoiceId/payments` | List invoice payments |
| POST | `/workspaces/:workspaceId/invoices/:invoiceId/payments` | Record a payment |
| POST | `/workspaces/:workspaceId/payments/:paymentId/reverse` | Reverse a recorded payment with a reason |

The stored invoice status values are `DRAFT`, `SENT`, `PARTIALLY_PAID`, `PAID` and `CANCELLED`. `OVERDUE` is a derived presentation state, not a persisted status. The API may return a derived `isOverdue` flag or calculated display state.

### 8.8 Expenses and expense categories

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/workspaces/:workspaceId/expense-categories` | List expense categories |
| POST | `/workspaces/:workspaceId/expense-categories` | Create a category |
| PATCH | `/workspaces/:workspaceId/expense-categories/:categoryId` | Update a category |
| DELETE | `/workspaces/:workspaceId/expense-categories/:categoryId` | Deactivate or remove an unused category |
| GET | `/workspaces/:workspaceId/expenses` | List and filter expenses |
| POST | `/workspaces/:workspaceId/expenses` | Create an expense |
| GET | `/workspaces/:workspaceId/expenses/:expenseId` | Get expense details |
| PATCH | `/workspaces/:workspaceId/expenses/:expenseId` | Update an eligible unpaid expense |
| POST | `/workspaces/:workspaceId/expenses/:expenseId/mark-paid` | Mark an expense as paid |
| POST | `/workspaces/:workspaceId/expenses/:expenseId/cancel` | Cancel an eligible expense |

A paid expense is immutable. Corrections must use the approved cancellation and replacement process. If an expense references a project, any supplied client must match that project's client. The API must not store a second independent client relationship that can contradict the project.

### 8.9 Dashboard and reports

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/workspaces/:workspaceId/dashboard/summary` | Get workspace dashboard metrics |
| GET | `/workspaces/:workspaceId/dashboard/recent-activity` | Get recent permitted activity |
| GET | `/workspaces/:workspaceId/reports/financial-summary` | Get financial summary for a date range |
| GET | `/workspaces/:workspaceId/reports/invoices` | Get invoice report data |
| GET | `/workspaces/:workspaceId/reports/expenses` | Get expense report data |
| GET | `/workspaces/:workspaceId/reports/projects` | Get project report data |
| GET | `/workspaces/:workspaceId/reports/export` | Generate an authorized report export |

Report endpoints must enforce role permissions and apply the same workspace filters as ordinary resource endpoints. Export formats and asynchronous export handling will be finalized during implementation planning.

### 8.10 Notifications

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/notifications` | List notifications for the authenticated user |
| GET | `/notifications/unread-count` | Get unread notification count |
| POST | `/notifications/:notificationId/read` | Mark a notification as read |
| POST | `/notifications/read-all` | Mark eligible notifications as read |

A notification must be visible only to its intended recipient. Workspace-scoped notifications must also be checked against the recipient's membership and workspace context. Global notifications must not be used to expose workspace data.

### 8.11 Attachments

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/workspaces/:workspaceId/attachments/upload-intents` | Request a short-lived upload authorization |
| POST | `/workspaces/:workspaceId/attachments/complete` | Confirm upload and create attachment metadata |
| GET | `/workspaces/:workspaceId/attachments/:attachmentId/download-url` | Request a short-lived authorized download URL |
| DELETE | `/workspaces/:workspaceId/attachments/:attachmentId` | Remove an attachment according to retention rules |

Supported attachment resource types are `CLIENT`, `PROJECT`, `TASK`, `QUOTATION`, `INVOICE` and `EXPENSE`.

### 8.12 Audit logs

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/workspaces/:workspaceId/audit-logs` | List audit events visible to an authorized role |
| GET | `/workspaces/:workspaceId/audit-logs/:auditLogId` | Get an audit event |

Audit logs are append-only. The API must not expose update or delete routes for audit records.

---

## 9. Representative endpoint contracts

The following examples establish payload conventions. Exact optional fields and validation limits must be finalized alongside the TypeScript request schemas.

### 9.1 Create a workspace

`POST /api/v1/workspaces`

Authentication: required.

Request:

```json
{
  "name": "JMDigital",
  "slug": "jmdigital",
  "currency": "LKR",
  "timezone": "Asia/Colombo"
}
```

Expected behaviour:

- Validate the workspace name, slug, currency and timezone.
- Create the workspace and initial OWNER membership in one transaction.
- Derive the owner user ID from the authenticated session.
- Do not accept a client-supplied owner user ID.

Response: `201 Created`.

### 9.2 Invite a member

`POST /api/v1/workspaces/{workspaceId}/invitations`

Permission: OWNER or permitted ADMIN.

Request:

```json
{
  "email": "member@example.com",
  "role": "TEAM_MEMBER"
}
```

Expected behaviour:

- Normalize and validate the email address.
- Validate that the inviter has permission to assign the requested role.
- Generate a cryptographically secure invitation token.
- Store only its hash, together with expiry and invitation metadata.
- Send the invitation through the configured email service.
- Do not expose the stored token hash in the response.
- Enforce invitation expiry and single-use acceptance.

Response:

```json
{
  "data": {
    "id": "invitation-uuid",
    "email": "member@example.com",
    "role": "TEAM_MEMBER",
    "status": "PENDING",
    "expiresAt": "2026-12-08T10:30:00.000Z"
  },
  "meta": {
    "requestId": "request-id"
  }
}
```

### 9.3 Accept an invitation

`POST /api/v1/invitations/accept`

Authentication: required. The authenticated account must have a verified email matching the invitation.

Request:

```json
{
  "token": "raw-invitation-token"
}
```

Expected behaviour:

- Hash the supplied token and find the matching invitation.
- Validate status, expiry and verified email match.
- Create or reactivate the membership according to the approved membership rules.
- Mark the invitation accepted.
- Perform membership and invitation updates atomically.
- Reject replay attempts and revoked or expired invitations.

### 9.4 Create a client

`POST /api/v1/workspaces/{workspaceId}/clients`

Permission: role must have client creation permission.

Request:

```json
{
  "name": "Example Business",
  "email": "contact@example.com",
  "phone": "+94110000000",
  "companyName": "Example Business (Pvt) Ltd",
  "address": "Colombo, Sri Lanka",
  "notes": "Initial client record"
}
```

Expected behaviour:

- Validate field lengths and formats.
- Set `workspaceId` from the validated route context, not from the request body.
- Record creator membership from the authenticated context where the schema supports it.
- Return only data the caller is permitted to view.

### 9.5 Create a project

`POST /api/v1/workspaces/{workspaceId}/projects`

Permission: OWNER, ADMIN or permitted PROJECT_MANAGER.

Request:

```json
{
  "name": "Website Redesign",
  "description": "Redesign and rebuild the company website.",
  "clientId": "client-uuid",
  "status": "PLANNING",
  "priority": "MEDIUM",
  "startDate": "2026-12-05",
  "dueDate": "2027-01-15",
  "budget": "250000.00",
  "currency": "LKR"
}
```

Expected behaviour:

- Verify that the client belongs to the same workspace.
- Validate date order and allowed status transitions.
- Validate currency and decimal budget.
- Create the project within the active workspace.
- Never accept a client ID from another workspace.

### 9.6 Create a task

`POST /api/v1/workspaces/{workspaceId}/projects/{projectId}/tasks`

Request:

```json
{
  "title": "Prepare homepage wireframe",
  "description": "Create the first homepage wireframe for review.",
  "assigneeMembershipId": "membership-uuid",
  "priority": "HIGH",
  "dueDate": "2026-12-12"
}
```

Expected behaviour:

- Verify the project belongs to the active workspace.
- If an assignee is supplied, verify that the membership is active and is an active member of this project.
- Validate due date and permitted task status.
- Create the task with the validated workspace and project context.

### 9.7 Create a quotation draft

`POST /api/v1/workspaces/{workspaceId}/quotations`

Request:

```json
{
  "clientId": "client-uuid",
  "title": "Website Development Proposal",
  "validUntil": "2027-01-15",
  "currency": "LKR",
  "notes": "Quotation notes",
  "items": [
    {
      "description": "Website design",
      "quantity": "1.000",
      "unit": "project",
      "unitPrice": "85000.00",
      "discount": "0.00"
    },
    {
      "description": "Website development",
      "quantity": "1.000",
      "unit": "project",
      "unitPrice": "150000.00",
      "discount": "5000.00"
    }
  ]
}
```

Expected behaviour:

- Verify the client belongs to the active workspace.
- Validate every item and calculate totals on the server.
- Allocate a quotation number using the workspace counter in the same transaction.
- Create the editable working quotation and its items.
- Do not trust client-submitted subtotal, tax or total values.

### 9.8 Create and send a quotation revision

Create a revision:

`POST /api/v1/workspaces/{workspaceId}/quotations/{quotationId}/revisions`

Request:

```json
{
  "notes": "Revision prepared for client review."
}
```

The server snapshots the current working quotation content and its items. The revision is immutable after creation.

Send the revision:

`POST /api/v1/workspaces/{workspaceId}/quotations/{quotationId}/revisions/{revisionId}/send`

Request:

```json
{
  "recipientEmail": "contact@example.com",
  "message": "Please review the attached quotation."
}
```

Expected behaviour:

- Verify quotation and revision belong to the active workspace and each other.
- Verify the revision is eligible to be sent.
- Generate a dedicated, cryptographically secure acceptance token.
- Store only the token hash and expiry.
- Send a client-facing link through the configured email service.
- Do not expose the raw token in ordinary API logs or database records.

### 9.9 Public quotation acceptance

`POST /api/v1/public/quotation-acceptances`

Authentication: no ClientFlow session required. A valid dedicated quotation acceptance token is required.

Request:

```json
{
  "token": "raw-quotation-acceptance-token",
  "acceptedByName": "Client Representative",
  "acceptedByEmail": "contact@example.com"
}
```

Expected behaviour:

- Hash and validate the token.
- Check expiry, revision state and whether the token has already been used.
- Verify that the submitted email matches the intended recipient where that rule is configured.
- Record acceptance against the exact immutable revision.
- Update quotation pointers and state transactionally.
- Preserve any earlier accepted revision until a replacement revision is actually accepted.
- Do not allow this token to access unrelated quotation or workspace resources.

The raw token must not be written to application logs, analytics or error messages. Apply strict rate limits to this public endpoint.

### 9.10 Create an invoice from an accepted quotation revision

`POST /api/v1/workspaces/{workspaceId}/invoices/from-quotation-revision`

Permission: OWNER, ADMIN or ACCOUNTANT.

Request:

```json
{
  "quotationRevisionId": "quotation-revision-uuid",
  "issueDate": "2026-12-10",
  "dueDate": "2026-12-24",
  "notes": "Payment is due within 14 days."
}
```

Expected behaviour:

- Verify the revision belongs to the active workspace and is accepted.
- Create the invoice from the exact accepted revision snapshot.
- Copy client identity and address details into invoice snapshots.
- Allocate an invoice number transactionally.
- Calculate and store line and document totals on the server.
- Prevent more than one invoice from being created from the same accepted revision.
- Use an idempotency key for retry-safe creation.

**Database implementation dependency:** the database design and Prisma migrations must enforce the one-invoice-per-accepted-revision rule, preferably with a workspace-aware unique constraint for non-null `quotationRevisionId`. This constraint must be added to the database design and migration before this endpoint is implemented. Application checks alone are insufficient under concurrent requests.

### 9.11 Send an invoice

`POST /api/v1/workspaces/{workspaceId}/invoices/{invoiceId}/send`

Permission: OWNER, ADMIN or ACCOUNTANT.

Request:

```json
{
  "recipientEmail": "contact@example.com",
  "message": "Please find your invoice attached."
}
```

Expected behaviour:

- Verify the invoice is an eligible draft.
- Validate recipient and invoice details.
- Freeze the issued financial document fields according to the invoice rules.
- Set issue and due dates where not already set, following the approved business rules.
- Send the invoice using the configured email service.
- Record the state change in the audit log.
- Avoid sending duplicate messages when a request is retried.

### 9.12 Record a payment

`POST /api/v1/workspaces/{workspaceId}/invoices/{invoiceId}/payments`

Permission: OWNER, ADMIN or ACCOUNTANT.

Request:

```json
{
  "amount": "25000.00",
  "currency": "LKR",
  "paymentDate": "2026-12-15",
  "method": "BANK_TRANSFER",
  "reference": "BANK-REF-001",
  "notes": "First instalment"
}
```

Expected behaviour:

- Verify the invoice belongs to the active workspace and is eligible for payment.
- Validate currency and positive decimal amount.
- Recalculate outstanding balance inside a database transaction.
- Reject overpayment unless a future approved requirement explicitly supports it.
- Create the payment and update invoice payment state atomically.
- Use idempotency protection to prevent duplicate payment records on retries.
- Record the acting membership and audit event.

### 9.13 Reverse a payment

`POST /api/v1/workspaces/{workspaceId}/payments/{paymentId}/reverse`

Permission: OWNER, ADMIN or ACCOUNTANT.

Request:

```json
{
  "reason": "Payment was recorded against the wrong invoice."
}
```

Expected behaviour:

- Verify payment and invoice belong to the active workspace.
- Reject a second reversal.
- Require a meaningful reversal reason.
- Preserve the original payment record and add reversal metadata.
- Recalculate invoice balance and status transactionally.
- Record the actor, timestamp and reason in the audit log.

### 9.14 Mark an expense as paid

`POST /api/v1/workspaces/{workspaceId}/expenses/{expenseId}/mark-paid`

Permission: OWNER, ADMIN or ACCOUNTANT.

Request:

```json
{
  "paidAt": "2026-12-01T10:30:00.000Z",
  "paymentMethod": "CASH",
  "reference": "EXP-PAY-001"
}
```

Expected behaviour:

- Verify the expense belongs to the active workspace and is eligible for payment.
- Record payment time and acting membership.
- Make the paid expense immutable.
- Require cancellation and replacement for corrections.
- Record the state change in the audit log.

### 9.15 Request an attachment upload

`POST /api/v1/workspaces/{workspaceId}/attachments/upload-intents`

Request:

```json
{
  "resourceType": "PROJECT",
  "resourceId": "project-uuid",
  "fileName": "project-brief.pdf",
  "mimeType": "application/pdf",
  "fileSize": 524288
}
```

Expected response:

```json
{
  "data": {
    "uploadUrl": "short-lived-signed-upload-url",
    "uploadToken": "short-lived-upload-completion-token",
    "expiresAt": "2026-12-01T10:45:00.000Z"
  },
  "meta": {
    "requestId": "request-id"
  }
}
```

Expected behaviour:

- Verify the caller can access and attach files to the target resource.
- Validate file size, allowed MIME type and file extension.
- Generate a private storage key that is not derived directly from an untrusted filename.
- Issue a short-lived signed upload URL and completion token.
- Do not create a permanent Attachment record until upload completion has been verified.
- Do not expose permanent public object URLs.

The frontend uploads the binary file directly to the signed storage URL using the method and headers specified by the storage provider.

### 9.16 Complete an attachment upload

`POST /api/v1/workspaces/{workspaceId}/attachments/complete`

Request:

```json
{
  "uploadToken": "short-lived-upload-completion-token"
}
```

Expected behaviour:

- Validate the completion token and its expiry.
- Verify the uploaded object exists and matches the expected size and type.
- Re-check target resource authorization.
- Create Attachment metadata only after successful verification.
- Prevent completion token replay.
- Reject incomplete, mismatched or unsafe uploads.

### 9.17 Request an attachment download URL

`GET /api/v1/workspaces/{workspaceId}/attachments/{attachmentId}/download-url`

Expected behaviour:

- Verify workspace membership and permission to access the attachment's parent resource.
- Generate a short-lived signed download URL.
- Return no permanent public URL.
- Avoid disclosing storage keys or internal bucket details.

### 9.18 List notifications

`GET /api/v1/notifications?page=1&pageSize=20&status=UNREAD`

The endpoint returns only notifications belonging to the authenticated user. Workspace-scoped notification details must be checked against current membership and access permissions.

---

## 10. Business rules for API operations

### 10.1 Membership and invitations

- A user may belong to multiple workspaces.
- A membership is unique for a workspace and user.
- Removing a member must preserve historical references.
- Rejoining or reactivating a member must follow the approved membership lifecycle.
- The last active OWNER cannot be removed or demoted.
- Invitation acceptance requires an authenticated account with a verified matching email.
- Invitation tokens are stored as hashes, expire and can be used only once.

### 10.2 Clients, projects and tasks

- A client, project, task and related record must belong to the same workspace.
- A project must reference a client in its own workspace.
- A task assignee must have an active project membership.
- Resource IDs supplied in request bodies must be validated against the route workspace.
- Archiving or soft deletion must not erase historical financial references.

### 10.3 Quotations and invoices

- Quotation revisions are immutable snapshots.
- A sent or accepted revision must not change when working quotation content changes.
- Acceptance applies to the exact revision identified by its token.
- A previously accepted revision remains valid while a replacement revision is being prepared. It is superseded only when the replacement is accepted.
- An invoice created from a quotation must reference the exact accepted revision.
- A single accepted revision may produce at most one invoice.
- Invoice client details and line items must preserve historical snapshots.
- Issued invoice financial details must not be silently edited.

### 10.4 Payments

- Payment amounts must be positive decimal values.
- Payment currency must match the invoice currency in the initial release.
- Overpayment is rejected.
- Payment creation and invoice balance updates must be atomic.
- Reversal preserves the original payment record and records reversal metadata.
- A reversed payment must not be reversed again.
- Invoice outstanding balance is calculated from valid, non-reversed payments.

### 10.5 Expenses

- Expense amounts use decimal-safe values.
- A project-linked expense must reference a project in the active workspace.
- If a client is supplied alongside a project, it must match the project's client.
- Paid expenses are immutable.
- Corrections to paid expenses use cancellation and replacement.

### 10.6 Document numbering

Quotation and invoice numbers are generated by the backend using a workspace-specific counter and the relevant document type/year rules. Number allocation must occur transactionally to avoid duplicates under concurrent requests.

---

## 11. Idempotency and transaction safety

### 11.1 Idempotency keys

The following operations must support idempotency keys:

- Creating an invoice from an accepted quotation revision.
- Recording a payment.
- Sending an invoice or quotation revision where retrying could duplicate an external message.
- Completing an attachment upload.
- Any other externally retried operation that can create duplicate business effects.

The client sends:

```http
Idempotency-Key: <unique-client-generated-value>
```

The backend stores the key scoped to the authenticated actor and operation context, together with a request fingerprint and the completed result. Reuse with the same request returns the original result. Reuse with a different request body returns `409 IDEMPOTENCY_CONFLICT`.

The persistence mechanism and retention period are implementation decisions. The database design must be updated if a dedicated idempotency table is selected.

### 11.2 Transaction boundaries

Use database transactions for operations that must succeed or fail together, including:

- Workspace creation and initial OWNER membership.
- Invitation acceptance and membership activation.
- Project creation with initial project members where applicable.
- Quotation revision snapshot creation.
- Quotation acceptance and parent pointer/state updates.
- Invoice creation, number allocation and quotation conversion.
- Payment creation and invoice balance/status updates.
- Payment reversal and invoice balance/status updates.
- Expense payment state changes.
- Attachment metadata creation after verified upload.
- Audit event creation for business state changes.

External email and object-storage operations cannot be part of a PostgreSQL transaction. Use an outbox or retryable job pattern where needed so database state and external delivery remain reliable.

---

## 12. File storage and attachment security

- Store objects in a private S3-compatible storage provider through a provider abstraction.
- Store an opaque `storageKey` in the database, not a permanent public `fileUrl`.
- Use short-lived signed upload and download URLs.
- Validate file type, size and target resource permissions on the backend.
- Do not trust browser-provided MIME types alone. Verify file content where practical.
- Generate storage keys on the server.
- Prevent path traversal and unsafe filenames.
- Do not permit a user to attach a file to a resource outside their active workspace.
- Apply malware scanning where supported by the selected provider or deployment architecture.
- Delete or retain objects according to the attachment lifecycle and retention policy.
- Never include signed URLs, upload tokens or private storage keys in application logs.

---

## 13. Security, privacy and operational requirements

### 13.1 Input validation

- Validate all request bodies, route parameters and query parameters with Zod.
- Reject unexpected or invalid fields where strict validation is appropriate.
- Enforce length, numeric range, enum and date constraints.
- Normalize emails and other identifiers consistently.
- Use parameterized database access through Prisma and approved raw SQL only.

### 13.2 Rate limiting

Apply configurable rate limits to authentication-related endpoints, invitation actions, public quotation acceptance, file upload authorization and other abuse-sensitive operations. Exact thresholds must be chosen from deployment capacity and observed usage rather than hard-coded in this design.

### 13.3 Logging and audit

- Include a request ID in API responses and structured server logs.
- Log relevant security and operational events.
- Do not log passwords, session cookies, authorization headers, raw invitation tokens, quotation acceptance tokens, signed storage URLs or sensitive personal data.
- Record important business actions in append-only audit logs.
- Audit events must include workspace context and acting membership where applicable.

### 13.4 CORS and transport

- Use HTTPS in production.
- Configure an explicit CORS origin allowlist.
- Allow credentials only for trusted origins.
- Do not use wildcard CORS with credentialed requests.
- Apply secure cookie and CSRF configuration consistent with the actual frontend/backend deployment domains.

### 13.5 Data disclosure

- Return only fields needed by the caller.
- Apply role and resource-level filtering to list, detail, dashboard and report endpoints.
- Do not reveal whether an inaccessible cross-workspace resource exists.
- Do not expose internal database errors or stack traces.
- Public token endpoints must return minimal information.

---

## 14. API versioning and compatibility

- The initial business API version is `v1`.
- Breaking changes require a new major API version or a documented migration strategy approved before release.
- Additive optional response fields may be introduced without changing the major version.
- Removing fields, changing meanings, changing enum semantics or changing required request fields are breaking changes.
- Deprecated fields and routes must have a documented removal plan.
- The OpenAPI specification should be generated or maintained from the final implementation schemas to reduce drift between code and this document.

---

## 15. Testing requirements

The API test suite must include unit, integration and end-to-end coverage as appropriate.

### 15.1 Authentication and authorization

- Requests without a valid session are rejected.
- Expired sessions are rejected.
- Each role is tested against allowed and denied operations.
- OWNER-only protections are enforced.
- Suspended or removed memberships cannot access workspace resources.
- A workspace ID cannot be used to bypass membership checks.

### 15.2 Tenant isolation

- User A cannot read, update or delete User B's workspace records without membership and permission.
- Cross-workspace client, project, task, invoice and attachment IDs are rejected.
- Related-resource IDs are checked against the active workspace.
- RLS policies prevent cross-tenant access when application filters fail.
- Background jobs establish tenant context correctly.

### 15.3 Financial integrity

- Decimal calculations are correct and do not use binary floating-point arithmetic.
- Server totals cannot be overridden by client-submitted totals.
- Overpayments are rejected.
- Concurrent payment requests cannot exceed the outstanding balance.
- Payment reversal updates invoice balances correctly.
- Issued invoice snapshots remain unchanged.
- Duplicate quotation-to-invoice conversion is prevented.

### 15.4 Workflow integrity

- Invitation tokens expire and cannot be replayed.
- Invitation email must match the verified authenticated email.
- Task assignment requires active project membership.
- Quotation acceptance is tied to the exact revision.
- Expired or already-used quotation acceptance tokens are rejected.
- A replacement quotation revision does not invalidate an earlier accepted revision before the replacement is accepted.
- Paid expenses cannot be edited.
- Document numbers remain unique under concurrent requests.

### 15.5 Attachments and audit logs

- Unauthorized users cannot upload or download files.
- Expired signed URLs and completion tokens are rejected.
- File size and type restrictions are enforced.
- Attachment completion cannot be replayed.
- Audit records cannot be updated or deleted through the API.
- Sensitive tokens and storage URLs do not appear in logs.

### 15.6 Tooling

Planned test tooling:

- Vitest for unit tests.
- Supertest for Express API integration tests.
- Playwright for end-to-end user workflows.

---

## 16. Functional requirement traceability

This table maps the approved SRS functional requirement groups to the API route groups. The SRS remains authoritative if a route detail changes.

| SRS requirement | API coverage |
|---|---|
| FR-001 to FR-006 | Better Auth integration under `/api/auth/*`, account and session flows |
| FR-007 to FR-013 | Workspace routes |
| FR-014 to FR-020 | Members, invitations, invitation acceptance and authorization |
| FR-021 to FR-027 | Clients and client notes |
| FR-028 to FR-033 | Services |
| FR-034 to FR-040 | Projects and project members |
| FR-041 to FR-048 | Tasks and task comments |
| FR-049 to FR-056 | Quotations, revisions, sending, acceptance and invoice conversion |
| FR-057 to FR-065 | Invoice creation, issue, update, cancellation and retrieval |
| FR-066 to FR-070 | Payment recording, listing and reversal |
| FR-071 to FR-075 | Expense categories, expenses and payment state |
| FR-076 to FR-079 | Dashboard and analytics |
| FR-080 to FR-082 | Notifications |
| FR-083 to FR-090 | Reports, exports, attachments and audit logs |

---

## 17. Implementation decisions still to finalize

The following details must be resolved during implementation. They are intentionally not presented as completed decisions.

1. **Better Auth version and schema:** Confirm the installed version, generated model definitions, ID types, session configuration and Express handler integration.
2. **API origin and CORS:** Set actual development and production origins and cookie domain strategy.
3. **Workspace context and RLS:** Implement transaction-local PostgreSQL tenant context and verify the application database role cannot bypass RLS.
4. **Invoice conversion uniqueness:** Add and test a workspace-aware unique constraint for one invoice per accepted quotation revision.
5. **Idempotency persistence:** Select a storage model, retention period and cleanup policy for idempotency keys.
6. **File storage provider:** Select the S3-compatible provider, signed URL mechanism, maximum file size and allowed file types.
7. **Email provider:** Select the provider and retry/outbox approach for invitations, quotations, invoices and notifications.
8. **Public token policy:** Finalize invitation and quotation acceptance token lifetimes, expiry behaviour and rate limits.
9. **Rate limits:** Set deployment-appropriate limits for sensitive routes.
10. **Report exports:** Finalize supported formats and whether large exports run asynchronously.
11. **OpenAPI contract:** Generate or maintain the OpenAPI specification from implemented Zod schemas and route definitions.
12. **Exact payload fields:** Confirm optional fields, enum values and validation constraints against the final Prisma schema and service rules.

Any decision that changes the approved database model must also be reflected in `DATABASE_DESIGN.md` before implementation.

---

## 18. Approval and change control

This document establishes the initial API design baseline for ClientFlow. It is ready for review and implementation planning, but it is not evidence that the API has been implemented or tested.

Changes to route conventions, tenant isolation, authorization, financial workflows, public token handling or response contracts must be reviewed against the SRS, Architecture and Database Design documents.

Implementation changes must keep this document and the OpenAPI specification synchronized.
