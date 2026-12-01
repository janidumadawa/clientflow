# ClientFlow Database Design

| Document field | Value |
|---|---|
| Product | ClientFlow |
| Document | Database Design |
| Version | 1.0 |
| Status | Approved design baseline, pending Prisma implementation validation |
| Related document | [Software Requirements Specification](./SRS.md) |
| Database | PostgreSQL |
| ORM | Prisma |
| Architecture | Shared database, shared schema, workspace-based multi-tenancy |
| Reviewed models | 27 |

---

## 1. Purpose and design principles

This document defines the approved logical database design for ClientFlow. It records the model inventory, fields, relationships, tenant-isolation rules, constraints, indexes, financial invariants and implementation requirements.

The design is intended for freelancers and small digital agencies operating one or more independent workspaces.

The database follows these principles:

1. **Tenant isolation:** Every tenant-owned record is scoped to a workspace.
2. **Referential integrity:** Tenant-owned relationships include the workspace key wherever practical.
3. **Historical accuracy:** Financial documents preserve the values that were valid when they were issued or recorded.
4. **Precise money:** Monetary values use PostgreSQL decimal types, never floating-point types.
5. **Controlled lifecycle:** Important records are archived, soft-deleted, cancelled or reversed rather than casually removed.
6. **Auditable changes:** Important business actions are recorded in append-only audit logs.
7. **Atomic operations:** Document numbering, invitation acceptance, quotation acceptance, payment confirmation and reversals use database transactions.
8. **Authentication compatibility:** Authentication models must match the exact Better Auth version and generated schema used by the application.

This is a logical design baseline. It is not a claim that a Prisma schema, migration or live database has already been generated or tested.

## 2. Database architecture

### 2.1 PostgreSQL structure

ClientFlow uses one PostgreSQL database and one shared schema. Multiple workspaces share the same tables, with tenant-owned rows carrying a `workspaceId`.

This approach keeps deployment and operations manageable for the initial product while allowing the application to enforce strong workspace isolation.

### 2.2 Identifier strategy

- Application-owned tenant and business entity IDs use UUID values, represented as Prisma `String` fields with PostgreSQL UUID storage.
- Better Auth authentication IDs use the exact ID type and defaults required by the selected Better Auth schema. They must not be assumed to be UUIDs.
- Foreign-key field types must match the referenced primary-key types exactly.
- Document numbers are human-readable identifiers and are separate from database primary keys.

### 2.3 Date and time strategy

- Timestamps use timezone-aware PostgreSQL timestamp semantics and are stored in UTC.
- Calendar-only business dates, such as invoice issue dates, due dates, quotation validity dates and project dates, use PostgreSQL `DATE`.
- Workspace timezone is an IANA timezone identifier, defaulting to `Asia/Colombo`.
- Annual document numbering uses the calendar year in the workspace timezone.
- Overdue status is calculated using the workspace timezone and current outstanding balance.

### 2.4 Currency and decimal strategy

- Currency values use ISO 4217 currency codes, for example `LKR`, `USD` and `EUR`.
- Workspace currency defaults to `LKR`.
- Currency is configurable per workspace.
- Services and expenses may have their own currency.
- Quotations, quotation revisions, invoices, payments and project budgets retain their currency snapshots.
- No automatic currency conversion or exchange-rate automation is included in the initial release.
- Monetary amounts use an explicitly selected PostgreSQL `DECIMAL(p,s)` precision appropriate to the supported currencies and maximum expected values.
- Quantities and hours use decimal storage where fractional values are valid.

The final precision and scale must be selected before migrations are generated. All application calculations must use decimal arithmetic.

## 3. Model inventory

The approved design contains 27 models.

| # | Model | Purpose | Tenant-owned |
|---:|---|---|---|
| 1 | User | Global account identity | No |
| 2 | Session | Authentication sessions | No |
| 3 | Account | Authentication provider accounts | No |
| 4 | Verification | Verification and reset tokens | No |
| 5 | Workspace | Business workspace and tenant root | No, it is the tenant root |
| 6 | Membership | User's role and lifecycle within a workspace | Yes |
| 7 | Invitation | Invitation to join a workspace | Yes |
| 8 | Client | Customer or organisation | Yes |
| 9 | ClientNote | Internal client notes | Yes |
| 10 | Service | Reusable service or product catalogue entry | Yes |
| 11 | Project | Client project | Yes |
| 12 | ProjectMember | Membership assignment to a project | Yes |
| 13 | Task | Project task | Yes |
| 14 | TaskComment | Task discussion | Yes |
| 15 | Quotation | Quotation document identity and working state | Yes |
| 16 | QuotationItem | Editable quotation working items | Yes |
| 17 | QuotationRevision | Versioned quotation snapshot | Yes |
| 18 | QuotationRevisionItem | Line-item snapshot for a revision | Yes |
| 19 | Invoice | Invoice document and financial state | Yes |
| 20 | InvoiceItem | Invoice line-item snapshot | Yes |
| 21 | Payment | Payment record and reversal state | Yes |
| 22 | ExpenseCategory | Workspace expense categories | Yes |
| 23 | Expense | Business expense record | Yes |
| 24 | Notification | Global or workspace notification | Conditional |
| 25 | Attachment | Private file metadata and resource reference | Yes |
| 26 | AuditLog | Append-only activity history | Yes |
| 27 | WorkspaceCounter | Transaction-safe document counters | Yes |

## 4. Enumerations

The following enums define the approved domain values. Exact Prisma enum names and database mappings may be adjusted to match the implementation conventions without changing their meaning.

| Enum | Values |
|---|---|
| WorkspaceRole | OWNER, ADMIN, PROJECT_MANAGER, ACCOUNTANT, TEAM_MEMBER |
| MembershipStatus | ACTIVE, SUSPENDED, REMOVED |
| InvitationStatus | PENDING, ACCEPTED, REJECTED, EXPIRED, REVOKED |
| ClientType | INDIVIDUAL, COMPANY |
| ClientStatus | ACTIVE, ARCHIVED |
| ProjectStatus | PLANNING, IN_PROGRESS, ON_HOLD, COMPLETED, CANCELLED |
| ProjectPriority | LOW, MEDIUM, HIGH, URGENT |
| TaskStatus | TODO, IN_PROGRESS, IN_REVIEW, COMPLETED, BLOCKED |
| TaskPriority | LOW, MEDIUM, HIGH, URGENT |
| QuotationStatus | DRAFT, SENT, ACCEPTED, REJECTED, EXPIRED, CANCELLED |
| QuotationRevisionStatus | DRAFT, SENT, ACCEPTED, REJECTED, SUPERSEDED, CANCELLED |
| DiscountType | PERCENTAGE, FIXED |
| InvoiceStatus | DRAFT, SENT, PARTIALLY_PAID, PAID, CANCELLED |
| PaymentMethod | CASH, BANK_TRANSFER, CREDIT_CARD, DEBIT_CARD, CHEQUE, ONLINE, OTHER |
| PaymentStatus | PENDING, CONFIRMED, FAILED, REVERSED |
| ExpenseStatus | PENDING, PAID, CANCELLED |
| NotificationType | WORKSPACE_INVITATION, PROJECT_ASSIGNED, TASK_ASSIGNED, TASK_UPDATED, TASK_COMMENT, QUOTATION_SENT, QUOTATION_ACCEPTED, INVOICE_SENT, INVOICE_PAID, INVOICE_OVERDUE, PAYMENT_RECEIVED, EXPENSE_CREATED, SYSTEM |
| ResourceType | CLIENT, PROJECT, TASK, QUOTATION, INVOICE, EXPENSE |
| DocumentType | QUOTATION, INVOICE, PAYMENT, EXPENSE |

**Derived overdue state:** `OVERDUE` is deliberately excluded from the persisted `InvoiceStatus` enum. The API derives an overdue indicator when an invoice is sent, its due date has passed in the workspace timezone and its outstanding balance is greater than zero.

## 5. Model definitions

The field lists below describe the logical schema. Prisma relation fields, inverse collections and database-generated fields will be added during schema implementation. Fields required by Better Auth must be reconciled with its generated schema before implementation.

### 5.1 User

Global account identity. A user can belong to multiple workspaces.

| Field | Type | Rules |
|---|---|---|
| id | String | Primary key; exact Better Auth ID strategy |
| name | String | Required |
| email | String | Required, globally unique |
| emailVerified | Boolean | Default false |
| image | String? | Optional profile image |
| createdAt | DateTime | Required |
| updatedAt | DateTime | Updated on change |

Relations: Session, Account, Membership, Notification.

A User does not store a workspace role. Roles belong to Membership. User deletion must not cascade into historical business records. Account deactivation or anonymisation requires a separate policy.

### 5.2 Session

Global authentication session. No `workspaceId`.

| Field | Type | Rules |
|---|---|---|
| id | String | Primary key; Better Auth compatible |
| token | String | Required, unique |
| userId | String | Required FK to User |
| expiresAt | DateTime | Required |
| ipAddress | String? | Optional |
| userAgent | String? | Optional |
| createdAt | DateTime | Required |
| updatedAt | DateTime | Required |

A user may have multiple sessions. Deleting or revoking one session must not implicitly revoke other devices unless the user explicitly requests a global sign-out. Session deletion may cascade from User according to Better Auth requirements.

### 5.3 Account

Global authentication provider account. No `workspaceId`.

| Field | Type | Rules |
|---|---|---|
| id | String | Primary key; Better Auth compatible |
| userId | String | Required FK to User |
| accountId | String | Required provider account identifier |
| providerId | String | Required provider identifier |
| accessToken | String? | Protected secret |
| refreshToken | String? | Protected secret |
| idToken | String? | Protected secret |
| accessTokenExpiresAt | DateTime? | Optional |
| refreshTokenExpiresAt | DateTime? | Optional |
| scope | String? | Optional |
| password | String? | Hashed password only, if used by configured auth provider |
| createdAt | DateTime | Required |
| updatedAt | DateTime | Required |

OAuth tokens must be protected at rest and must never be written to application logs. The final field names and constraints must match Better Auth.

### 5.4 Verification

Global verification record. No mandatory User relation and no `workspaceId`.

| Field | Type | Rules |
|---|---|---|
| id | String | Primary key; Better Auth compatible |
| identifier | String | Required |
| value | String | Required verification value |
| expiresAt | DateTime | Required |
| createdAt | DateTime? | Optional if supported by auth schema |
| updatedAt | DateTime? | Optional if supported by auth schema |

Used for email verification, password reset and other Better Auth verification flows. Tokens must be one-time where applicable, expire, and be cleaned up after use or expiry.

### 5.5 Workspace

Tenant root and business settings.

| Field | Type | Rules |
|---|---|---|
| id | String | UUID primary key |
| name | String | Required |
| slug | String | Required, globally unique |
| description | String? | Optional |
| logo | String? | Optional logo reference |
| email | String? | Optional |
| phone | String? | Optional |
| website | String? | Optional |
| address | String? | Optional |
| city | String? | Optional |
| country | String? | Optional |
| currency | String | ISO 4217 code, default LKR |
| timezone | String | IANA timezone, default Asia/Colombo |
| createdAt | DateTime | Required |
| updatedAt | DateTime | Required |

Relations: Membership, Invitation, Client, Service, Project, Quotation, Invoice, Payment, ExpenseCategory, Expense, Notification, Attachment, AuditLog and WorkspaceCounter.

Workspace ownership is represented by an OWNER Membership, not by a separate ownerUserId field. Workspace creation and initial OWNER membership creation must be one transaction. Workspace deletion is restricted by historical records and must use a deliberate archival and retention process.

### 5.6 Membership

Connects a global User to a Workspace and assigns a workspace role.

| Field | Type | Rules |
|---|---|---|
| id | String | UUID primary key |
| workspaceId | String | Required FK to Workspace |
| userId | String | Required FK to User |
| role | WorkspaceRole | Default TEAM_MEMBER |
| status | MembershipStatus | Default ACTIVE |
| joinedAt | DateTime | Required, default now |
| leftAt | DateTime? | Set when membership is removed |
| createdAt | DateTime | Required |
| updatedAt | DateTime | Required |

Unique constraints: `[workspaceId, userId]`, `[workspaceId, id]` and `[workspaceId, id, userId]`.

The three-column unique key supports Notification's tenant and recipient integrity. Index `userId` and `[workspaceId, role]`.

A user has only one Membership row per Workspace, even after removal. Returning members reactivate the existing row. Suspended or removed memberships lose access, while historical business references remain intact.

The last active OWNER cannot be removed, suspended or downgraded. Ownership transfer must occur first. These lifecycle rules require transactional application logic.

### 5.7 Invitation

Invitation to join a Workspace. An invitation does not itself grant workspace access.

| Field | Type | Rules |
|---|---|---|
| id | String | UUID primary key |
| workspaceId | String | Required FK to Workspace |
| email | String | Required, normalized for comparisons |
| role | WorkspaceRole | Required; ordinary invitation cannot grant OWNER |
| tokenHash | String | Required, unique; raw token is never stored |
| status | InvitationStatus | Default PENDING |
| invitedByMembershipId | String | Required inviter Membership |
| expiresAt | DateTime | Required; normally seven days after creation |
| acceptedAt | DateTime? | Optional |
| createdAt | DateTime | Required |
| updatedAt | DateTime | Required |

The inviter relationship uses the composite key `[workspaceId, invitedByMembershipId]` to Membership `[workspaceId, id]`.

There must not be duplicate active pending invitations for the same normalized email and Workspace. Use a PostgreSQL partial unique index or an equivalent serialised transactional strategy.

Acceptance requires an authenticated user whose verified email matches the invitation. Membership creation and invitation acceptance occur in one transaction. Retain invitation history after acceptance, rejection, expiry or revocation.

### 5.8 Client

Customer or organisation managed by a Workspace.

| Field | Type | Rules |
|---|---|---|
| id | String | UUID primary key |
| workspaceId | String | Required FK to Workspace |
| type | ClientType | Required |
| name | String | Required |
| contactPerson | String? | Optional |
| email | String? | Optional |
| phone | String? | Optional |
| alternatePhone | String? | Optional |
| website | String? | Optional |
| address | String? | Optional |
| city | String? | Optional |
| state | String? | Optional |
| postalCode | String? | Optional |
| country | String? | Optional |
| status | ClientStatus | Default ACTIVE |
| createdByMembershipId | String | Required creator Membership |
| createdAt | DateTime | Required |
| updatedAt | DateTime | Required |

Unique tenant key: `[workspaceId, id]`. Creator uses a composite Membership FK. Relations: ClientNote, Project, Quotation, Invoice and Expense.

Client email is not globally unique and is not required to be unique within a workspace. Archive rather than delete clients with historical activity. Issued financial documents retain client snapshots.

### 5.9 ClientNote

Private internal note attached to a Client.

| Field | Type | Rules |
|---|---|---|
| id | String | UUID primary key |
| workspaceId | String | Required |
| clientId | String | Required Client FK |
| content | String | Required |
| createdByMembershipId | String | Required creator Membership |
| createdAt | DateTime | Required |
| updatedAt | DateTime | Required |
| deletedAt | DateTime? | Soft deletion timestamp |

Composite FKs enforce that Client and creator Membership belong to the same Workspace. Soft-deleted notes are hidden from normal views. Preserve original creator and creation time.

### 5.10 Service

Reusable service or product catalogue entry.

| Field | Type | Rules |
|---|---|---|
| id | String | UUID primary key |
| workspaceId | String | Required |
| name | String | Required |
| description | String? | Optional |
| unit | String | Required, e.g. hour, day, project or item |
| unitPrice | Decimal | Non-negative |
| currency | String | ISO 4217 code |
| isActive | Boolean | Default true |
| createdByMembershipId | String | Required creator Membership |
| createdAt | DateTime | Required |
| updatedAt | DateTime | Required |

A Service belongs to one Workspace. Service references in quotation and invoice items are optional. Financial line items preserve their own name, description, unit, quantity, unit price and line total. Deactivate services rather than deleting those referenced by historical documents.

### 5.11 Project

Project for a Client within a Workspace.

| Field | Type | Rules |
|---|---|---|
| id | String | UUID primary key |
| workspaceId | String | Required |
| clientId | String | Required Client FK |
| name | String | Required |
| description | String? | Optional |
| status | ProjectStatus | Required |
| priority | ProjectPriority | Required |
| startDate | Date | Calendar date |
| dueDate | Date | Calendar date |
| completedAt | DateTime? | Completion timestamp |
| budget | Decimal? | Optional, non-negative |
| currency | String? | Required when budget is set |
| archivedAt | DateTime? | Archive timestamp |
| createdByMembershipId | String | Required creator Membership |
| createdAt | DateTime | Required |
| updatedAt | DateTime | Required |

Composite tenant keys and FKs enforce same-workspace Client and creator references. Due date must not precede start date. Relations: ProjectMember, Task, Quotation, Invoice, Expense and Attachment (through resource reference). Archived projects remain stored and can be restored.

### 5.12 ProjectMember

Assignment of a Membership to a Project, with historical removal information.

| Field | Type | Rules |
|---|---|---|
| id | String | UUID primary key |
| workspaceId | String | Required |
| projectId | String | Required Project FK |
| membershipId | String | Required assigned Membership |
| assignedAt | DateTime | Required |
| assignedByMembershipId | String | Required assigning Membership |
| createdAt | DateTime | Required |
| removedAt | DateTime? | Soft removal timestamp |
| removedByMembershipId | String? | Membership that removed assignment |

All Project and Membership relationships must be workspace-scoped. Active assignment uniqueness is implemented by a PostgreSQL partial unique index on `(workspaceId, projectId, membershipId) WHERE removedAt IS NULL`.

Removed assignments remain historical records. Reassignment creates a new ProjectMember row. A removed or suspended workspace member cannot access the project even if historical assignment rows remain.

### 5.13 Task

Task belonging to a Project.

| Field | Type | Rules |
|---|---|---|
| id | String | UUID primary key |
| workspaceId | String | Required |
| projectId | String | Required Project FK |
| title | String | Required |
| description | String? | Optional |
| status | TaskStatus | Required |
| priority | TaskPriority | Required |
| assigneeMembershipId | String? | Optional assigned Membership |
| createdByMembershipId | String | Required creator Membership |
| startDate | Date? | Optional calendar date |
| dueDate | Date? | Optional calendar date |
| completedAt | DateTime? | Optional completion timestamp |
| estimatedHours | Decimal? | Optional, non-negative |
| createdAt | DateTime | Required |
| updatedAt | DateTime | Required |

A Task has one optional assignee. If assigned, that Membership must be active and have an active ProjectMember assignment for the same Project. Validate this in the assignment transaction. The Task retains its historical assignee Membership reference after that member leaves; access is still denied until an authorised member reassigns the Task.

Task due date must not precede start date when both are supplied. Completing a Task sets completedAt; reopening clears it. Relations: TaskComment and Attachment through resource reference.

### 5.14 TaskComment

Comment attached to a Task.

| Field | Type | Rules |
|---|---|---|
| id | String | UUID primary key |
| workspaceId | String | Required |
| taskId | String | Required Task FK |
| content | String | Required |
| createdByMembershipId | String | Required creator Membership |
| editedAt | DateTime? | Optional edit timestamp |
| deletedAt | DateTime? | Soft deletion timestamp |
| createdAt | DateTime | Required |
| updatedAt | DateTime | Required |

Composite FKs enforce same-workspace Task and author. Authors can edit their own comments; authorised administrators can moderate. Soft deletion preserves historical attribution.

### 5.15 Quotation

Quotation document identity, client/project association and editable working state.

| Field | Type | Rules |
|---|---|---|
| id | String | UUID primary key |
| workspaceId | String | Required |
| clientId | String | Required Client FK |
| projectId | String? | Optional Project FK |
| quotationNumber | String | Required, workspace-unique |
| status | QuotationStatus | Aggregate display/cache only; not revision source of truth |
| currentRevisionId | String? | Optional pointer to current active revision |
| latestAcceptedRevisionId | String? | Optional pointer to latest accepted revision |
| createdByMembershipId | String | Required creator Membership |
| createdAt | DateTime | Required |
| updatedAt | DateTime | Required |

Unique key: `[workspaceId, quotationNumber]`. Composite FKs enforce the Workspace, Client, optional Project and creator Membership.

QuotationItem stores the editable working items. QuotationRevision stores versioned snapshots. The parent quotation's current and latest-accepted revision pointers must refer to revisions belonging to that same quotation and Workspace. Enforce this with composite keys/FKs where practical and transactional application checks. A cached parent status must be updated in the same transaction as revision lifecycle changes. The authoritative status of an issued version is QuotationRevision.status.

Document number format: `QUO-YYYY-0001`.

### 5.16 QuotationItem

Editable working line item for a Quotation.

| Field | Type | Rules |
|---|---|---|
| id | String | UUID primary key |
| workspaceId | String | Required |
| quotationId | String | Required Quotation FK |
| serviceId | String? | Optional Service FK |
| name | String | Required snapshot/display name |
| description | String? | Optional |
| unit | String | Required |
| quantity | Decimal | Positive |
| unitPrice | Decimal | Non-negative |
| lineTotal | Decimal | Backend-calculated |
| sortOrder | Int | Required display order |
| createdAt | DateTime | Required |
| updatedAt | DateTime | Required |

Every item belongs to the same Workspace as its Quotation. Service is optional. Backend calculates lineTotal using decimal arithmetic. A quotation must contain at least one valid item before sending. These rows represent editable working content, not immutable historical evidence.

### 5.17 QuotationRevision

Versioned quotation snapshot and acceptance record.

| Field | Type | Rules |
|---|---|---|
| id | String | UUID primary key |
| workspaceId | String | Required |
| quotationId | String | Required parent Quotation |
| revisionNumber | Int | Sequential within quotation |
| status | QuotationRevisionStatus | Required |
| clientName | String | Client name snapshot |
| clientEmail | String? | Client email snapshot |
| clientAddress | String? | Client address snapshot |
| currency | String | ISO 4217 snapshot |
| subtotal | Decimal | Non-negative |
| discountType | DiscountType? | Optional |
| discountValue | Decimal | Non-negative |
| discountAmount | Decimal | Backend-calculated |
| taxRate | Decimal | Non-negative |
| taxAmount | Decimal | Backend-calculated |
| total | Decimal | Backend-calculated |
| notes | String? | Optional snapshot |
| termsAndConditions | String? | Optional snapshot |
| changeReason | String? | Optional revision explanation |
| createdByMembershipId | String | Required creator Membership |
| sentAt | DateTime? | Optional |
| acceptedAt | DateTime? | Optional |
| rejectedAt | DateTime? | Optional |
| validUntil | Date | Calendar validity date |
| acceptanceTokenHash | String? | Hash only, never raw token |
| acceptanceTokenExpiresAt | DateTime? | Secure link expiry |
| acceptedByEmail | String? | Email recorded at acceptance |
| createdAt | DateTime | Required |

Unique key: `[workspaceId, quotationId, revisionNumber]`. Revision and creator Membership must belong to the same Workspace. Revision items are stored in QuotationRevisionItem.

A revision captures client, currency, terms and financial values so that later changes to Client, Service or Quotation do not rewrite the historical offer. Draft revisions may be edited before sending. Once sent, the revision's offer snapshot is locked. A sent or accepted quotation is revised by creating a new revision, not by overwriting the prior one.

The previous accepted revision remains valid while a replacement is being prepared or is awaiting acceptance. Only when the replacement is accepted does the previous accepted revision become SUPERSEDED. Acceptance, parent pointer updates and superseding the previous accepted revision occur in one transaction.

Acceptance tokens are generated securely, stored only as hashes, expire, and are consumed or invalidated after use. Acceptance must validate the exact revision, its status, expiry and token. Manual acceptance by an authorised workspace member must also record the acceptance event.

### 5.18 QuotationRevisionItem

Immutable line-item snapshot belonging to a QuotationRevision once sent.

| Field | Type | Rules |
|---|---|---|
| id | String | UUID primary key |
| workspaceId | String | Required |
| revisionId | String | Required QuotationRevision FK |
| serviceId | String? | Optional Service reference |
| name | String | Required item snapshot |
| description | String? | Optional snapshot |
| unit | String | Required snapshot |
| quantity | Decimal | Positive |
| unitPrice | Decimal | Non-negative snapshot |
| lineTotal | Decimal | Backend-calculated |
| sortOrder | Int | Required |
| createdAt | DateTime | Required |

All relationships are tenant-scoped. The item snapshot is not changed when the referenced Service changes. Once its revision is sent, it is immutable.

### 5.19 Invoice

Invoice document and financial state.

| Field | Type | Rules |
|---|---|---|
| id | String | UUID primary key |
| workspaceId | String | Required |
| clientId | String | Required Client FK |
| projectId | String? | Optional Project FK |
| quotationRevisionId | String? | Optional exact accepted revision |
| invoiceNumber | String | Required, workspace-unique |
| status | InvoiceStatus | Persisted lifecycle state |
| clientName | String | Client name snapshot |
| clientEmail | String? | Client email snapshot |
| clientAddress | String? | Billing address snapshot |
| issueDate | Date | Calendar date |
| dueDate | Date | Calendar date |
| currency | String | ISO 4217 snapshot |
| subtotal | Decimal | Non-negative |
| discountType | DiscountType? | Optional |
| discountValue | Decimal | Non-negative |
| discountAmount | Decimal | Backend-calculated |
| taxRate | Decimal | Non-negative |
| taxAmount | Decimal | Backend-calculated |
| total | Decimal | Backend-calculated |
| paidAmount | Decimal | Derived/cache, transactionally maintained |
| balanceDue | Decimal | Derived/cache, transactionally maintained |
| notes | String? | Optional |
| termsAndConditions | String? | Optional |
| createdByMembershipId | String | Required creator Membership |
| sentAt | DateTime? | Optional |
| paidAt | DateTime? | Optional |
| cancelledAt | DateTime? | Optional |
| createdAt | DateTime | Required |
| updatedAt | DateTime | Required |

Unique key: `[workspaceId, invoiceNumber]`. The optional quotationRevisionId references the exact accepted QuotationRevision. The parent quotation is derived through that revision; Invoice does not store a separate quotationId.

The invoice, Client, Project, QuotationRevision and creator Membership must belong to the same Workspace. When generated from a quotation, the invoice must reference an accepted revision and preserve its relevant client and financial snapshot. A manual invoice has no quotation revision.

An invoice must contain at least one item before sending. Sent invoice financial details and items are locked. Corrections use cancellation and a replacement invoice. Cancelled invoices cannot receive payments.

Document number format: `INV-YYYY-0001`.

Persisted statuses are DRAFT, SENT, PARTIALLY_PAID, PAID and CANCELLED. OVERDUE is derived by the API when the invoice is sent, its due date has passed in the Workspace timezone and its balance is greater than zero.

### 5.20 InvoiceItem

Invoice line-item snapshot.

| Field | Type | Rules |
|---|---|---|
| id | String | UUID primary key |
| workspaceId | String | Required |
| invoiceId | String | Required Invoice FK |
| serviceId | String? | Optional Service reference |
| name | String | Required snapshot |
| description | String? | Optional snapshot |
| unit | String | Required snapshot |
| quantity | Decimal | Positive |
| unitPrice | Decimal | Non-negative |
| lineTotal | Decimal | Backend-calculated |
| sortOrder | Int | Required |
| createdAt | DateTime | Required |
| updatedAt | DateTime | Required |

All references are tenant-scoped. Items are locked when the invoice is sent. Service changes do not alter historical invoice items.

### 5.21 Payment

Payment recorded against one Invoice.

| Field | Type | Rules |
|---|---|---|
| id | String | UUID primary key |
| workspaceId | String | Required |
| invoiceId | String | Required Invoice FK |
| paymentNumber | String | Required, workspace-unique |
| amount | Decimal | Positive |
| currency | String | Must match invoice currency |
| paymentMethod | PaymentMethod | Required |
| status | PaymentStatus | Required |
| transactionReference | String? | Optional |
| paymentDate | Date | Calendar date |
| notes | String? | Optional |
| createdByMembershipId | String | Required creator Membership |
| reversedAt | DateTime? | Reversal timestamp |
| reversedByMembershipId | String? | Reversing Membership |
| reversalReason | String? | Required when reversed |
| createdAt | DateTime | Required |
| updatedAt | DateTime | Required |

Unique key: `[workspaceId, paymentNumber]`. Payment, Invoice and creator Membership must belong to the same Workspace. The reversing Membership must also belong to the same Workspace.

Only CONFIRMED payments reduce the invoice balance. PENDING and FAILED payments do not. Confirmed payments are not edited or deleted. Reversal changes the original record to REVERSED and records who reversed it, when and why. The original amount, payment date and reference remain preserved.

Payment currency must match invoice currency. Overpayments are prohibited. Cancelled invoices cannot receive new payments. Confirmation and reversal recalculate invoice paidAmount and balanceDue in the same transaction.

Document number format: `PAY-YYYY-0001`.

### 5.22 ExpenseCategory

Workspace expense category.

| Field | Type | Rules |
|---|---|---|
| id | String | UUID primary key |
| workspaceId | String | Required |
| name | String | Required |
| description | String? | Optional |
| color | String? | Optional presentation value |
| icon | String? | Optional presentation value |
| isActive | Boolean | Default true |
| createdByMembershipId | String | Required creator Membership |
| createdAt | DateTime | Required |
| updatedAt | DateTime | Required |

Unique key: `[workspaceId, name]`. Default categories may be created when a Workspace is provisioned. Categories are deactivated rather than deleted when referenced by expenses.

### 5.23 Expense

Business expense record.

| Field | Type | Rules |
|---|---|---|
| id | String | UUID primary key |
| workspaceId | String | Required |
| expenseNumber | String | Required, workspace-unique |
| categoryId | String | Required ExpenseCategory FK |
| projectId | String? | Optional Project FK |
| clientId | String? | Optional Client FK |
| title | String | Required |
| description | String? | Optional |
| amount | Decimal | Positive |
| currency | String | ISO 4217 code |
| expenseDate | Date | Calendar date when expense occurred |
| paymentMethod | PaymentMethod | Required |
| referenceNumber | String? | Optional |
| status | ExpenseStatus | Required |
| notes | String? | Optional |
| createdByMembershipId | String | Required creator Membership |
| paidAt | DateTime? | When marked paid |
| paidByMembershipId | String? | Membership that marked paid |
| createdAt | DateTime | Required |
| updatedAt | DateTime | Required |

Unique key: `[workspaceId, expenseNumber]`. Category, optional Project, optional Client and Membership references must be workspace-consistent.

An expense may be general, associated with a Client, associated with a Project, or associated with both. If both Project and Client are provided, the Client must be the Client associated with that Project. If only Project is provided, its Client can be derived through Project. Validate this rule transactionally.

PENDING expenses can be edited. PAID expenses are immutable. Corrections require cancelling the original and creating a replacement. Only PAID expenses count as actual spending. Cancellation does not delete the record. Currency is recorded per expense.

Document number format: `EXP-YYYY-0001`.

### 5.24 Notification

Notification delivered to a User globally or within a Workspace.

| Field | Type | Rules |
|---|---|---|
| id | String | UUID primary key |
| workspaceId | String? | Null for global notification |
| userId | String | Required recipient User |
| recipientMembershipId | String? | Required for workspace notification |
| type | NotificationType | Required |
| title | String | Required |
| message | String | Required |
| resourceType | ResourceType? | Optional |
| resourceId | String? | Optional |
| isRead | Boolean | Default false |
| readAt | DateTime? | Optional |
| deletedAt | DateTime? | Soft deletion timestamp |
| createdAt | DateTime | Required |

User is referenced by userId. For workspace notifications, the composite FK `[workspaceId, recipientMembershipId, userId]` references Membership `[workspaceId, id, userId]`.

Add a database CHECK constraint requiring either both workspaceId and recipientMembershipId to be NULL for a global notification, or both to be non-NULL for a workspace notification. The composite FK is bypassed for the global NULL case. Workspace notification access must still be checked against active membership and permissions.

### 5.25 Attachment

Private file metadata associated with a supported business resource.

| Field | Type | Rules |
|---|---|---|
| id | String | UUID primary key |
| workspaceId | String | Required |
| fileName | String | Original display filename |
| storageKey | String | Required private object key |
| mimeType | String | Required validated media type |
| fileSize | BigInt | Required, positive, maximum 25 MB |
| resourceType | ResourceType | Required |
| resourceId | String | Required resource identifier |
| uploadedByMembershipId | String | Required uploader Membership |
| deletedAt | DateTime? | Soft deletion timestamp |
| createdAt | DateTime | Required |
| updatedAt | DateTime | Required |

Supported resources: Client, Project, Task, Quotation, Invoice and Expense.

The resource reference is polymorphic and cannot be represented as a conventional FK to all six possible tables. Backend services must verify that the resource exists, belongs to the same Workspace and is accessible to the current member. Every download must repeat the authorization check.

Files are stored privately in an S3-compatible storage provider. storageKey is not a public URL. Temporary signed URLs are generated only after authorization. Validate file type, size and upload content. Use safe generated object keys. Soft-delete metadata and clean up stored objects through a controlled process. Never expose permanent public access.

### 5.26 AuditLog

Append-only record of important Workspace activity.

| Field | Type | Rules |
|---|---|---|
| id | String | UUID primary key |
| workspaceId | String | Required |
| actorMembershipId | String? | Optional Membership; null for system event |
| action | String | Required action code |
| resourceType | ResourceType | Required |
| resourceId | String? | Optional resource identifier |
| description | String | Required human-readable summary |
| metadata | Json? | Optional structured context |
| ipAddress | String? | Optional |
| userAgent | String? | Optional |
| createdAt | DateTime | Required |

Workspace is required. Actor Membership, when present, must belong to the same Workspace. AuditLog is append-only and permanently retained under the approved product policy. Ordinary application roles must not update or delete audit records. Use database permissions and, where appropriate, triggers to strengthen this rule.

Record important business, financial, membership and security events. Never record passwords, raw authentication tokens, private keys or other secrets. System-generated events may have a null actor.

### 5.27 WorkspaceCounter

Atomic yearly counter for human-readable document numbers.

| Field | Type | Rules |
|---|---|---|
| id | String | UUID primary key |
| workspaceId | String | Required Workspace FK |
| documentType | DocumentType | Required |
| year | Int | Workspace-local calendar year |
| currentValue | BigInt | Non-negative counter |
| createdAt | DateTime | Required |
| updatedAt | DateTime | Required |

Unique key: `[workspaceId, documentType, year]`.

Counter allocation must be atomic and transaction-safe. The year is determined using the Workspace timezone. Cancelled document numbers are never reused. The generated number is stored on the business document and remains independent of the counter row.

## 6. Relationship overview

### 6.1 Authentication and tenancy

- User 1:M Session
- User 1:M Account
- User 1:M Membership
- Workspace 1:M Membership
- Workspace 1:M Invitation
- Membership 1:M Invitation as inviter
- User 1:M Notification

Workspace ownership is represented by an active OWNER Membership.

### 6.2 Client and delivery management

- Workspace 1:M Client
- Client 1:M ClientNote
- Workspace 1:M Service
- Client 1:M Project
- Project 1:M ProjectMember
- Membership 1:M ProjectMember
- Project 1:M Task
- Task 1:M TaskComment
- Membership is referenced for creators, assignees, commenters and assignment actors.

Task assignment requires an active ProjectMember assignment for the same Project.

### 6.3 Quotations and invoicing

- Client 1:M Quotation
- Project 0..1:M Quotation
- Quotation 1:M QuotationItem
- Quotation 1:M QuotationRevision
- QuotationRevision 1:M QuotationRevisionItem
- Service 0..1:M quotation and revision items
- QuotationRevision 0..1:M Invoice as the exact source revision
- Invoice 1:M InvoiceItem
- Invoice 1:M Payment

Invoice references quotationRevisionId only. The parent Quotation is derived through the revision.

### 6.4 Expenses and supporting records

- Workspace 1:M ExpenseCategory
- ExpenseCategory 1:M Expense
- Project 0..1:M Expense
- Client 0..1:M Expense
- Workspace 1:M Notification, Attachment, AuditLog and WorkspaceCounter
- Membership is referenced for notification recipient, attachment uploader, audit actor and expense payment confirmation.

Attachment and AuditLog resource references are polymorphic and application-validated.

## 7. Complete ER diagram

The diagram shows principal relationships. Composite tenant keys, optionality and application-managed polymorphic references are described in the model definitions and constraint sections.

```mermaid
erDiagram
    USER ||--o{ SESSION : has
    USER ||--o{ ACCOUNT : has
    USER ||--o{ MEMBERSHIP : joins
    USER ||--o{ NOTIFICATION : receives

    WORKSPACE ||--o{ MEMBERSHIP : contains
    WORKSPACE ||--o{ INVITATION : issues
    MEMBERSHIP ||--o{ INVITATION : invites

    WORKSPACE ||--o{ CLIENT : manages
    MEMBERSHIP ||--o{ CLIENT : creates
    CLIENT ||--o{ CLIENT_NOTE : has
    MEMBERSHIP ||--o{ CLIENT_NOTE : writes

    WORKSPACE ||--o{ SERVICE : offers
    MEMBERSHIP ||--o{ SERVICE : creates

    WORKSPACE ||--o{ PROJECT : manages
    CLIENT ||--o{ PROJECT : owns
    MEMBERSHIP ||--o{ PROJECT : creates
    PROJECT ||--o{ PROJECT_MEMBER : assigns
    MEMBERSHIP ||--o{ PROJECT_MEMBER : participates
    MEMBERSHIP ||--o{ PROJECT_MEMBER : assigns_member

    PROJECT ||--o{ TASK : contains
    MEMBERSHIP ||--o{ TASK : creates
    MEMBERSHIP o|--o{ TASK : assigned_to
    TASK ||--o{ TASK_COMMENT : has
    MEMBERSHIP ||--o{ TASK_COMMENT : writes

    WORKSPACE ||--o{ QUOTATION : manages
    CLIENT ||--o{ QUOTATION : receives
    PROJECT o|--o{ QUOTATION : relates_to
    MEMBERSHIP ||--o{ QUOTATION : creates
    QUOTATION ||--o{ QUOTATION_ITEM : contains
    SERVICE o|--o{ QUOTATION_ITEM : references
    QUOTATION ||--o{ QUOTATION_REVISION : versions
    MEMBERSHIP ||--o{ QUOTATION_REVISION : creates
    QUOTATION_REVISION ||--o{ QUOTATION_REVISION_ITEM : contains
    SERVICE o|--o{ QUOTATION_REVISION_ITEM : references

    WORKSPACE ||--o{ INVOICE : manages
    CLIENT ||--o{ INVOICE : receives
    PROJECT o|--o{ INVOICE : relates_to
    MEMBERSHIP ||--o{ INVOICE : creates
    QUOTATION_REVISION o|--o{ INVOICE : source_for
    INVOICE ||--|{ INVOICE_ITEM : contains
    SERVICE o|--o{ INVOICE_ITEM : references
    INVOICE ||--o{ PAYMENT : receives
    MEMBERSHIP ||--o{ PAYMENT : records
    MEMBERSHIP o|--o{ PAYMENT : reverses

    WORKSPACE ||--o{ EXPENSE_CATEGORY : defines
    MEMBERSHIP ||--o{ EXPENSE_CATEGORY : creates
    WORKSPACE ||--o{ EXPENSE : records
    EXPENSE_CATEGORY ||--o{ EXPENSE : categorizes
    PROJECT o|--o{ EXPENSE : relates_to
    CLIENT o|--o{ EXPENSE : relates_to
    MEMBERSHIP ||--o{ EXPENSE : creates
    MEMBERSHIP o|--o{ EXPENSE : marks_paid

    WORKSPACE ||--o{ NOTIFICATION : generates
    MEMBERSHIP o|--o{ NOTIFICATION : receives_in_workspace
    WORKSPACE ||--o{ ATTACHMENT : stores
    MEMBERSHIP ||--o{ ATTACHMENT : uploads
    WORKSPACE ||--o{ AUDIT_LOG : records
    MEMBERSHIP o|--o{ AUDIT_LOG : performs
    WORKSPACE ||--o{ WORKSPACE_COUNTER : maintains
```

Verification is intentionally independent of a mandatory User FK to remain compatible with Better Auth verification flows. Attachment and AuditLog resource references are polymorphic and are not conventional ER foreign-key relationships.

## 8. Tenant isolation and Row-Level Security

### 8.1 Application-level tenant enforcement

Every request to a tenant-owned resource must:

1. Authenticate the User.
2. Resolve the active Workspace.
3. Verify an ACTIVE Membership for that User and Workspace.
4. Authorise the action against the Membership role and relevant resource permissions.
5. Scope all reads, updates and deletes by workspaceId.
6. Validate that every referenced tenant-owned record belongs to the same Workspace.

Never trust workspaceId, membershipId, role or resource ownership supplied by a client without server-side verification.

### 8.2 Composite foreign keys

For tenant-owned relationships, use composite keys where practical. Common pattern:

- Parent unique key: `[workspaceId, id]`.
- Child relation fields: `[workspaceId, parentId]`.
- Referenced key: `[workspaceId, id]`.

For Membership references that must also prove recipient identity, use `[workspaceId, id, userId]`.

Use restrictive deletion behavior for historical business references. Avoid `SetNull` on a composite relation if it would attempt to null a required workspaceId. Optional references should use a deletion policy compatible with all participating columns.

### 8.3 PostgreSQL RLS

RLS provides an additional tenant-isolation layer.

Implementation requirements:

- Enable RLS on tenant-owned tables.
- Set the active tenant context transaction-locally for each request transaction.
- Ensure the application database role does not have BYPASSRLS and is not a table owner that bypasses policies.
- Use separate migration/administration credentials where elevated access is required.
- Define explicit policies for reads and writes.
- Treat background jobs and scheduled tasks as explicit tenant-scoped actors.
- Test missing tenant context, cross-tenant reads, cross-tenant writes and connection-pool reuse.

The application must not rely on RLS alone. Service-level authorization and tenant-scoped queries remain mandatory.

## 9. Constraints, unique indexes and performance indexes

### 9.1 Required unique constraints

| Model | Constraint |
|---|---|
| User | Unique email |
| Session | Unique token |
| Workspace | Unique slug |
| Membership | Unique workspaceId + userId |
| Membership | Unique workspaceId + id + userId |
| Invitation | Unique tokenHash |
| Client | Unique workspaceId + id |
| Project | Unique workspaceId + id |
| Quotation | Unique workspaceId + quotationNumber |
| QuotationRevision | Unique workspaceId + quotationId + revisionNumber |
| Invoice | Unique workspaceId + invoiceNumber |
| Payment | Unique workspaceId + paymentNumber |
| Expense | Unique workspaceId + expenseNumber |
| ExpenseCategory | Unique workspaceId + name |
| WorkspaceCounter | Unique workspaceId + documentType + year |

### 9.2 PostgreSQL partial unique indexes

These indexes require SQL migrations and may not be fully represented by Prisma schema declarations:

- Active ProjectMember: unique `(workspaceId, projectId, membershipId) WHERE removedAt IS NULL`.
- Active pending Invitation: unique normalized `(workspaceId, email)` where status is PENDING and invitation has not expired/revoked. Because expiry is time-dependent, do not rely on a partial-index predicate using the current time. Expired invitations should be transitioned to EXPIRED before a new pending invitation is issued, or use a transactionally maintained active marker.
- Any future single-active-revision invariant should be enforced through a clear current-revision pointer and transaction logic, or a carefully designed partial unique index if the state model permits it.

### 9.3 Recommended query indexes

Add indexes based on actual query patterns and verify them with query plans. Initial candidates:

- Membership: `userId`, `[workspaceId, role]`, `[workspaceId, status]`.
- Invitation: `[workspaceId, status]`, `[workspaceId, email]`, `expiresAt`.
- Client: `[workspaceId, status]`, `[workspaceId, name]`.
- ClientNote: `[workspaceId, clientId, createdAt]`.
- Service: `[workspaceId, isActive]`, `[workspaceId, name]`.
- Project: `[workspaceId, status]`, `[workspaceId, clientId]`, `[workspaceId, dueDate]`.
- ProjectMember: `[workspaceId, projectId]`, `[workspaceId, membershipId]`.
- Task: `[workspaceId, projectId, status]`, `[workspaceId, assigneeMembershipId]`, `[workspaceId, dueDate]`.
- TaskComment: `[workspaceId, taskId, createdAt]`.
- Quotation: `[workspaceId, clientId]`, `[workspaceId, status]`.
- QuotationRevision: `[workspaceId, quotationId, revisionNumber]`, `[workspaceId, status]`.
- Invoice: `[workspaceId, clientId]`, `[workspaceId, status]`, `[workspaceId, dueDate]`.
- Payment: `[workspaceId, invoiceId]`, `[workspaceId, status]`, `[workspaceId, paymentDate]`.
- Expense: `[workspaceId, expenseDate]`, `[workspaceId, categoryId]`, `[workspaceId, projectId]`, `[workspaceId, status]`.
- Notification: `[userId, isRead, createdAt]`, `[workspaceId, recipientMembershipId, isRead]`.
- Attachment: `[workspaceId, resourceType, resourceId]`, `[workspaceId, uploadedByMembershipId]`.
- AuditLog: `[workspaceId, createdAt]`, `[workspaceId, actorMembershipId]`, `[workspaceId, resourceType, resourceId]`, `[workspaceId, action]`.
- WorkspaceCounter: unique key is also the main lookup key.

Do not add every possible index blindly. Validate workload, selectivity and write overhead during implementation.

## 10. Database CHECK constraints and validation rules

The following should be enforced in the database where practical, with matching application validation:

- Monetary amounts and quantities must be within allowed non-negative/positive ranges.
- Invoice total, paidAmount and balanceDue must be valid and consistent.
- Expense amount must be positive.
- Service unitPrice must be non-negative.
- Project budget must be non-negative when present.
- Task estimatedHours must be non-negative when present.
- Discount values, tax rates and calculated amounts must be valid.
- WorkspaceCounter currentValue must be non-negative.
- Attachment fileSize must be greater than zero and no more than 25 MB.
- Notification must be either global (workspaceId and recipientMembershipId both null) or workspace-scoped (both non-null).
- Reversed Payment must have reversal metadata, including timestamp, actor and reason.
- PAID Expense must have paidAt and paidByMembershipId.
- Optional Project and Client on Expense must be consistent when both are supplied.
- Project dueDate must not precede startDate.
- Task dueDate must not precede startDate when both are supplied.
- Quotation and invoice must contain at least one line item before sending.

Some rules depend on multiple rows or related records and cannot be expressed as simple CHECK constraints. They must be enforced transactionally in the application or through carefully designed database triggers.

## 11. Financial calculation rules

### 11.1 Quotation and invoice calculations

For each line item:

`lineTotal = quantity × unitPrice`

`subtotal = sum(lineTotal)`

Discount is calculated according to DiscountType:

- PERCENTAGE: discountValue is a percentage of the subtotal.
- FIXED: discountValue is a fixed monetary amount in the document currency.

`taxableAmount = subtotal - discountAmount`

`taxAmount = taxableAmount × taxRate`

`total = taxableAmount + taxAmount`

The backend must define rounding rules and apply them consistently at the currency's supported minor-unit precision. Client-provided calculated totals must never be trusted.

### 11.2 Invoice payment calculations

`paidAmount = sum(amount for CONFIRMED payments)`

`balanceDue = total - paidAmount`

Rules:

- Only CONFIRMED payments reduce the balance.
- PENDING and FAILED payments do not reduce the balance.
- REVERSED payments no longer count towards paidAmount.
- Overpayments are prohibited.
- Payment confirmation and reversal recalculate invoice totals in the same transaction.
- A cancelled invoice cannot accept a new payment.
- PAID is reached when balanceDue is zero and the invoice is not cancelled.
- PARTIALLY_PAID applies when confirmed payments are greater than zero and balanceDue remains positive.
- SENT applies when no confirmed payment has been received.
- OVERDUE is an API-derived indicator, not a persisted InvoiceStatus.

### 11.3 Expense reporting

Only PAID expenses count towards actual spending. PENDING and CANCELLED expenses are excluded from actual-spend totals. Expense currency remains attached to each record. Cross-currency totals must not be silently summed without an explicit conversion policy, which is outside the initial scope.

## 12. Transaction boundaries

The following operations require database transactions:

1. Workspace creation plus initial OWNER Membership.
2. Invitation acceptance plus Membership creation and invitation status update.
3. Ownership transfer plus role/status changes.
4. Project assignment and removal, including validation of active Membership.
5. Task assignment, including validation of active ProjectMember assignment.
6. Quotation revision creation and sequential revision numbering.
7. Quotation sending and immutable revision snapshot creation.
8. Quotation acceptance, token consumption, accepted pointer update and superseding the previous accepted revision.
9. Invoice creation from an accepted QuotationRevision.
10. Invoice sending and item lock transition.
11. Document counter allocation and document creation.
12. Payment confirmation and invoice balance recalculation.
13. Payment reversal and invoice balance recalculation.
14. Expense transition to PAID with paidAt and paidByMembershipId.
15. Any operation that updates a parent summary or pointer and its related child record.

Use atomic counter updates or row-level locking to prevent duplicate document and revision numbers under concurrent requests.

## 13. Deletion, archival and historical retention

| Record | Policy |
|---|---|
| User | Deactivation/anonymisation policy; preserve business history |
| Session | Revoke/delete when expired or signed out |
| Account | Remove only through controlled account lifecycle |
| Verification | Consume and clean up expired records |
| Workspace | Archive/deactivate; no casual cascading deletion |
| Membership | SUSPENDED or REMOVED; preserve history |
| Invitation | Retain status history |
| Client | Archive |
| ClientNote | Soft delete |
| Service | Deactivate |
| Project | Archive |
| ProjectMember | Soft removal with history |
| Task | Preserve for project history |
| TaskComment | Soft delete |
| Quotation | Preserve revisions and status history |
| QuotationItem | Editable working content; preserve sent snapshots in revisions |
| QuotationRevision | Preserve historical revisions |
| QuotationRevisionItem | Preserve with revision |
| Invoice | Preserve; cancel rather than delete |
| InvoiceItem | Preserve with invoice |
| Payment | Preserve; reverse rather than delete |
| ExpenseCategory | Deactivate |
| Expense | Cancel rather than delete |
| Notification | Soft delete |
| Attachment | Soft delete metadata; controlled object cleanup |
| AuditLog | Append-only, permanently retained |
| WorkspaceCounter | Preserve to prevent number reuse |

Any legal, privacy or regulatory retention requirement must be handled through an explicit policy. Permanent audit retention is the approved product design baseline, subject to applicable law and any future approved policy change.

## 14. Authentication integration requirements

Before creating migrations:

1. Select and pin the Better Auth package version.
2. Generate or inspect its official schema for the configured authentication features.
3. Confirm User, Session, Account and Verification field names, types, indexes, defaults and relations.
4. Confirm whether additional Better Auth models are required by enabled plugins.
5. Align User ID and foreign-key types.
6. Avoid manually changing Better Auth-managed tables in ways that break its adapter.
7. Add application-specific relations and constraints without changing required Better Auth semantics.

The auth models in this document are the approved logical inventory, not a substitute for version-specific Better Auth schema generation.

## 15. Prisma and PostgreSQL implementation notes

- Use Prisma models for standard entities, scalar fields, relations and ordinary indexes.
- Use explicit SQL migration files for PostgreSQL-specific partial unique indexes, CHECK constraints, RLS policies, triggers or other features not fully expressible in Prisma schema.
- Review composite relations carefully. All participating field types must match.
- Optional composite relations must be tested for correct NULL behavior.
- Avoid `onDelete: SetNull` when a composite FK includes a required workspaceId.
- Use restrictive deletion behavior for historical business relationships.
- Use Decimal for money and fractional quantities, BigInt for file sizes and counter values where required.
- Confirm Prisma generator configuration against the selected Prisma version.
- Keep migrations reproducible and review generated SQL before applying to shared environments.

## 16. Testing requirements

Before production deployment, implement automated tests for:

### Tenant isolation
- A user cannot read another workspace's records.
- A user cannot create cross-workspace relationships.
- RLS denies access when tenant context is missing.
- Pooled database connections do not leak tenant context.
- Removed and suspended members cannot access workspace data.

### Membership and invitations
- A Workspace cannot lose its last active OWNER.
- Duplicate memberships cannot be created.
- Invitation tokens are stored as hashes.
- Invitation acceptance requires the matching authenticated email.
- Expired, revoked and accepted invitations cannot be reused.

### Projects and tasks
- ProjectMember active assignment uniqueness is enforced.
- Task assignee must be an active ProjectMember for that Project.
- Historical assignee references remain after membership removal.
- Cross-workspace project assignments are rejected.

### Quotations and invoices
- Revision numbering remains unique under concurrent requests.
- Sent revision snapshots cannot be changed.
- Previous accepted revision remains valid while a replacement is pending.
- Accepting a replacement supersedes the previous accepted revision atomically.
- Invoice references the exact accepted revision.
- Client and financial snapshots remain unchanged after source records change.
- Document numbers are unique and never reused.

### Payments and expenses
- Only confirmed payments affect invoice balances.
- Payment overpayment is rejected.
- Reversal restores the invoice balance correctly.
- Reversed payments remain auditable.
- Cancelled invoices reject payments.
- Only paid expenses count as actual spend.
- Paid expense records cannot be edited through ordinary operations.

### Attachments and audit logs
- Unauthorized users cannot obtain signed file URLs.
- Cross-workspace attachment references are rejected.
- Unsupported resource types are rejected.
- Audit logs cannot be updated or deleted by the application role.
- Secrets are excluded from audit metadata.

## 17. Outstanding implementation decisions

The following are intentionally left for implementation-time validation rather than guessed in the logical design:

1. Exact Better Auth version and generated authentication schema.
2. Exact Prisma version and generator configuration.
3. Decimal precision and scale for money and quantities.
4. Exact PostgreSQL RLS policy SQL and transaction-context mechanism.
5. SQL implementation of partial indexes, CHECK constraints and any triggers.
6. Exact relation mapping and composite-FK syntax supported by the selected Prisma version.
7. Whether quotation current-revision pointers are implemented as composite database FKs or validated transactional references.
8. Final index tuning based on observed query patterns.

These are technical implementation choices. They do not reopen the approved product relationships or scope.

## 18. Approval and change control

This document consolidates the approved model and relationship reviews. Changes to the logical model, financial invariants, tenant boundaries, historical retention or product scope must be reviewed and recorded before implementation.

**Current status:** Logical database design prepared for owner review. Prisma schema generation and migrations are not yet approved or completed.
