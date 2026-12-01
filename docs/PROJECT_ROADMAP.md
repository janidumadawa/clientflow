# ClientFlow Project Roadmap

| Document field | Value |
|---|---|
| Product | ClientFlow |
| Document | Project Roadmap |
| Version | 1.0 |
| Status | Initial development roadmap |
| Product type | Multi-tenant SaaS business management platform |
| Primary audience | Freelancers and small digital agencies |
| Related documents | [SRS](./SRS.md), [Architecture](./ARCHITECTURE.md), [Database Design](./DATABASE_DESIGN.md), [API Documentation](./API_DOCUMENTATION.md) |

---

## 1. Purpose

This roadmap defines the planned implementation sequence for ClientFlow. It converts the approved requirements and design documents into manageable development phases, milestones, dependencies and completion criteria.

The roadmap is intentionally phase-based rather than tied to fixed calendar dates. Phase duration will depend on implementation complexity, testing results and available development time.

This is a planning baseline. A phase is not considered complete merely because its code has been written. Its acceptance criteria, tests and documentation must also be satisfied.

## 2. Product objective

Build a production-minded, multi-tenant SaaS platform that allows freelancers and small digital agencies to manage their business operations through independent workspaces.

The product scope includes:

- Authentication and account management.
- Workspaces, memberships, invitations and role-based access.
- Client relationship management.
- Services catalogue.
- Projects, project members, tasks and comments.
- Quotations, immutable revisions and client acceptance.
- Invoices, payments and payment reversals.
- Expense tracking.
- Dashboard, analytics and reports.
- Notifications.
- Private attachments and audit logs.

The approved SRS defines the authoritative scope. Features listed as out of scope in the SRS must not be added to the initial release without an approved scope change.

## 3. Delivery approach

### 3.1 Development principles

1. Build incrementally, with a working and testable application at the end of each phase.
2. Complete foundational architecture before implementing business modules.
3. Implement authentication, workspace membership and tenant isolation before exposing tenant-owned data.
4. Keep the backend modular and enforce business rules in service and data-access layers.
5. Use database constraints and transactions for critical integrity requirements.
6. Test authorization and cross-workspace isolation from the beginning, not only before release.
7. Keep API documentation, database design and implementation synchronized.
8. Prefer small, reviewable changes and commit completed work to GitHub regularly.
9. Avoid building all frontend screens before the corresponding backend contracts and business rules are understood.
10. Do not mark a milestone complete while critical security or data-integrity tests are failing.

### 3.2 Repository structure

The approved monorepo structure is:

```text
clientflow/
├── frontend/
├── backend/
├── docs/
│   ├── SRS.md
│   ├── ARCHITECTURE.md
│   ├── DATABASE_DESIGN.md
│   ├── API_DOCUMENTATION.md
│   └── PROJECT_ROADMAP.md
├── .gitignore
└── README.md
```

The exact internal package and source folder structure will be finalized during Phase 1.

### 3.3 Planned technology stack

| Area | Planned technology |
|---|---|
| Frontend framework | Next.js, React, TypeScript |
| Styling | Tailwind CSS |
| UI components | shadcn/ui |
| Charts | Recharts |
| Backend | Node.js, Express.js, TypeScript |
| Request validation | Zod |
| ORM | Prisma |
| Database | PostgreSQL, hosted on Neon |
| Authentication | Better Auth |
| Unit testing | Vitest |
| API integration testing | Supertest |
| End-to-end testing | Playwright |
| Frontend hosting | Vercel |
| Backend hosting | Render |
| File storage | S3-compatible provider abstraction |
| Version control | Git and GitHub |

Technology versions must be selected and recorded during implementation. The exact Better Auth schema and Prisma compatibility must be verified before generating production migrations.

---

## 4. Development phases

## Phase 0: Product and technical planning

**Status:** Design baseline substantially completed.

### Objectives

Confirm the product scope, architecture, database structure and API conventions before coding begins.

### Completed planning deliverables

- [x] Product concept and target audience defined.
- [x] Initial product scope documented.
- [x] Software Requirements Specification prepared and approved.
- [x] System architecture documented.
- [x] Multi-tenant approach selected.
- [x] Database model inventory and relationships reviewed.
- [x] Database design documented.
- [x] REST API route convention selected.
- [x] API documentation prepared.
- [x] Initial development roadmap prepared.

### Remaining planning follow-ups

- [ ] Review the API documentation against implementation details before coding.
- [ ] Add the one-invoice-per-accepted-quotation-revision uniqueness rule to the database design.
- [ ] Decide and document the idempotency persistence strategy.
- [ ] Confirm exact package versions and deployment configuration during Phase 1.

### Exit criteria

The product and design baselines are understood, and any design changes discovered during implementation are recorded in the relevant documents.

---

## Phase 1: Repository and application foundation

**Status:** Not started.

### Objectives

Create the frontend and backend applications, establish development tooling and prepare the database connection.

### Backend tasks

- [ ] Initialize the backend TypeScript project.
- [ ] Configure Express.js.
- [ ] Establish a modular backend folder structure.
- [ ] Configure environment variable loading and validation.
- [ ] Add centralized error handling.
- [ ] Add request ID generation and structured logging.
- [ ] Configure Zod validation patterns.
- [ ] Configure Prisma and PostgreSQL connectivity.
- [ ] Add health-check endpoint.
- [ ] Configure Vitest and Supertest.
- [ ] Establish linting and formatting rules.

### Frontend tasks

- [ ] Initialize the Next.js App Router application.
- [ ] Configure TypeScript and Tailwind CSS.
- [ ] Install and configure shadcn/ui.
- [ ] Establish the approved light theme and orange accent system.
- [ ] Define typography, spacing, color tokens and reusable layout primitives.
- [ ] Create the application shell and responsive navigation foundation.
- [ ] Configure environment variables and API client conventions.
- [ ] Establish frontend linting and formatting rules.

### Repository and automation tasks

- [ ] Add root-level scripts where useful.
- [ ] Configure Git ignore rules and safe environment-file handling.
- [ ] Add example environment files without secrets.
- [ ] Add a basic GitHub Actions workflow for linting, type checking and tests.
- [ ] Document local setup and development commands in README.

### Deliverables

- Working frontend development server.
- Working backend development server.
- Validated database connection.
- Shared repository conventions.
- Initial automated quality checks.

### Exit criteria

Both applications start locally, environment configuration is validated, the backend health check works, the database can be reached and the initial CI checks pass.

---

## Phase 2: Database schema, authentication and workspace foundation

**Status:** Not started.

**Dependency:** Phase 1.

### Objectives

Implement the identity and tenancy foundation. This phase is a security gate for every later business module.

### Database tasks

- [ ] Confirm the exact Better Auth version and generated schema.
- [ ] Reconcile Better Auth identifiers with the application ID strategy.
- [ ] Implement the authentication models and required relationships.
- [ ] Implement Workspace, Membership, Invitation and WorkspaceCounter.
- [ ] Implement initial indexes, unique constraints and check constraints.
- [ ] Add the quotation-to-invoice uniqueness requirement to the database design and schema plan.
- [ ] Select the idempotency persistence approach and document it.
- [ ] Generate and review Prisma migrations.
- [ ] Create a repeatable local migration and seed workflow.

### Authentication tasks

- [ ] Integrate Better Auth with Express.
- [ ] Configure sign-up, sign-in, sign-out and session handling.
- [ ] Configure secure cookies and trusted frontend origins.
- [ ] Configure the frontend Better Auth client.
- [ ] Implement protected frontend routes and session-aware navigation.
- [ ] Implement account profile retrieval and update flows supported by the selected auth configuration.

### Workspace and access tasks

- [ ] Create a workspace with an initial OWNER membership in one transaction.
- [ ] List workspaces available to the authenticated user.
- [ ] Retrieve and update permitted workspace settings.
- [ ] Implement workspace membership lookup and active-membership checks.
- [ ] Implement invitation creation, resend, revocation and acceptance.
- [ ] Enforce verified-email matching during invitation acceptance.
- [ ] Implement role and permission checks.
- [ ] Protect last-active-OWNER rules.
- [ ] Implement workspace context middleware and tenant-aware data access.
- [ ] Implement and test PostgreSQL RLS policies where configured.

### Frontend screens

- [ ] Sign-up and sign-in.
- [ ] Account profile basics.
- [ ] Workspace creation.
- [ ] Workspace selection.
- [ ] Workspace settings basics.
- [ ] Member list and invitation management.
- [ ] Invitation acceptance flow.

### Security tests

- [ ] Unauthenticated access is rejected.
- [ ] Suspended and removed memberships are rejected.
- [ ] Users cannot access a workspace without active membership.
- [ ] Role restrictions are enforced by the backend.
- [ ] The last active OWNER cannot be removed or demoted.
- [ ] Cross-workspace IDs cannot bypass tenant isolation.
- [ ] Invitation tokens expire and cannot be replayed.

### Deliverables

A user can create an account, create or join a workspace, manage permitted members and access only workspaces where they have active membership.

### Exit criteria

Authentication, membership, invitations, role enforcement and tenant-isolation tests pass. No business module should proceed to production-style implementation before this gate is satisfied.

---

## Phase 3: Client management and services catalogue

**Status:** Not started.

**Dependency:** Phase 2.

### Objectives

Build the first business records used by projects and financial documents.

### Client management tasks

- [ ] Implement Client model and migrations.
- [ ] Implement client create, list, detail, update and soft-delete operations.
- [ ] Add search, pagination, filtering and sorting.
- [ ] Implement ClientNote create, list, update and soft-delete operations.
- [ ] Apply role and resource-level access checks.
- [ ] Add audit events for important client changes.

### Services catalogue tasks

- [ ] Implement Service model and migrations.
- [ ] Implement service create, list, detail, update and archive/deactivation operations.
- [ ] Support reusable service descriptions and pricing information.
- [ ] Preserve historical descriptions and prices when used in quotations and invoices.

### Frontend screens

- [ ] Client list and search.
- [ ] Create and edit client forms.
- [ ] Client detail view.
- [ ] Client notes.
- [ ] Services list.
- [ ] Create and edit service forms.

### Tests

- [ ] Client records are workspace-scoped.
- [ ] Client notes cannot cross client or workspace boundaries.
- [ ] Role restrictions are enforced.
- [ ] Soft-deleted records follow the approved visibility rules.
- [ ] Service updates do not alter historical financial snapshots.

### Deliverables

A workspace can manage its clients, client notes and reusable service catalogue.

### Exit criteria

Client and service workflows operate through the frontend and API, with tenant and role tests passing.

---

## Phase 4: Projects, project members and task management

**Status:** Not started.

**Dependency:** Phase 3.

### Objectives

Provide the project delivery workflow that connects clients, team members and tasks.

### Backend tasks

- [ ] Implement Project and ProjectMember models.
- [ ] Implement project creation, listing, detail, updates and archival.
- [ ] Validate project client belongs to the same workspace.
- [ ] Implement project member assignment and removal.
- [ ] Implement Task and TaskComment models.
- [ ] Implement task creation, listing, update and permitted deletion.
- [ ] Implement task status, priority and due-date validation.
- [ ] Validate task assignee is an active member of the same project.
- [ ] Preserve historical assignee references when project membership ends.
- [ ] Add audit events for important project and task changes.

### Frontend screens

- [ ] Project overview.
- [ ] Project list and filters.
- [ ] Create and edit project.
- [ ] Project detail page.
- [ ] Project member management.
- [ ] Task list and task detail.
- [ ] Task assignment and status updates.
- [ ] Task comments.

### Tests

- [ ] Project client belongs to the active workspace.
- [ ] Project members belong to the same workspace.
- [ ] Task assignees have active project membership.
- [ ] A removed project member cannot receive new task assignments.
- [ ] Historical task references remain valid.
- [ ] Project and task permissions match the role matrix.

### Deliverables

A workspace can manage client projects, assign team members and coordinate project tasks.

### Exit criteria

A complete client-to-project-to-task workflow works, with correct access restrictions and relationship integrity.

---

## Phase 5: Quotations and revision-based client acceptance

**Status:** Not started.

**Dependency:** Phase 3. Phase 4 is recommended for a more complete project workflow but is not a strict technical dependency.

### Objectives

Build quotation preparation, revision history and secure client acceptance.

### Backend tasks

- [ ] Implement Quotation and QuotationItem.
- [ ] Implement QuotationRevision and QuotationRevisionItem.
- [ ] Implement quotation number allocation.
- [ ] Implement editable quotation drafts.
- [ ] Implement server-side line, discount, tax and total calculations according to the approved rules.
- [ ] Implement immutable revision snapshots.
- [ ] Implement revision sending.
- [ ] Implement secure acceptance-token generation and hashed storage.
- [ ] Implement public quotation acceptance.
- [ ] Implement internal authorized acceptance where required.
- [ ] Update quotation state and revision pointers transactionally.
- [ ] Implement email delivery through the selected provider or outbox pattern.
- [ ] Add audit events for quotation lifecycle actions.

### Frontend screens

- [ ] Quotation list.
- [ ] Create quotation.
- [ ] Quotation editor and item management.
- [ ] Quotation preview.
- [ ] Revision history.
- [ ] Send quotation flow.
- [ ] Public client review and acceptance page.

### Tests

- [ ] Revision snapshots remain immutable.
- [ ] Editing working content does not change sent revisions.
- [ ] Acceptance applies to the exact revision.
- [ ] Expired and replayed tokens are rejected.
- [ ] Earlier accepted revisions remain valid until a replacement is accepted.
- [ ] Totals are calculated by the backend.
- [ ] Document numbering is safe under concurrent requests.

### Deliverables

A user can prepare a quotation, create a revision, send it to a client and record secure acceptance of that exact revision.

### Exit criteria

The full quotation lifecycle works, revision integrity is protected and public acceptance security tests pass.

---

## Phase 6: Invoices and payment management

**Status:** Not started.

**Dependency:** Phase 5 for quotation conversion. Standalone invoice drafts may be developed earlier within this phase if needed.

### Objectives

Build invoice creation, issuing, payment recording and payment reversal with strong financial integrity.

### Backend tasks

- [ ] Implement Invoice and InvoiceItem.
- [ ] Implement Payment.
- [ ] Implement invoice number allocation.
- [ ] Implement standalone invoice draft creation.
- [ ] Implement invoice creation from an exact accepted quotation revision.
- [ ] Enforce one invoice per accepted quotation revision at database level.
- [ ] Snapshot client and line-item details.
- [ ] Implement invoice issue/send and cancellation rules.
- [ ] Implement payment recording.
- [ ] Implement outstanding balance calculation.
- [ ] Implement payment reversal metadata and workflow.
- [ ] Implement idempotency for invoice conversion and payment creation.
- [ ] Ensure payment and invoice updates are transactional.
- [ ] Implement invoice overdue as a derived state.
- [ ] Add audit events for financial state changes.

### Frontend screens

- [ ] Invoice list and filters.
- [ ] Create invoice.
- [ ] Convert accepted quotation revision to invoice.
- [ ] Invoice detail and preview.
- [ ] Issue/send invoice.
- [ ] Record payment.
- [ ] Payment history.
- [ ] Reverse payment with reason.
- [ ] Outstanding and overdue indicators.

### Tests

- [ ] Money values use decimal-safe arithmetic.
- [ ] Server calculates totals.
- [ ] Invoice snapshots remain unchanged after issue.
- [ ] One accepted quotation revision cannot create multiple invoices.
- [ ] Concurrent payment requests cannot exceed outstanding balance.
- [ ] Duplicate payment requests are protected by idempotency.
- [ ] Payment reversal preserves the original payment and recalculates balances.
- [ ] Derived overdue state respects workspace timezone and outstanding balance.

### Deliverables

A workspace can issue invoices, record payments, view outstanding balances and reverse incorrect payment records without destroying financial history.

### Exit criteria

Financial integrity, duplicate-operation, concurrency and authorization tests pass. No known critical financial correctness defects remain.

---

## Phase 7: Expense management

**Status:** Not started.

**Dependency:** Phase 2. Phase 4 is recommended for project-linked expense reporting.

### Objectives

Allow a workspace to record and manage business expenses.

### Backend tasks

- [ ] Implement ExpenseCategory.
- [ ] Implement Expense.
- [ ] Implement category create, list, update and deactivation.
- [ ] Implement expense create, list, detail and eligible updates.
- [ ] Implement project and client consistency validation.
- [ ] Implement mark-paid workflow.
- [ ] Implement cancellation and replacement workflow.
- [ ] Preserve paid expense history.
- [ ] Add audit events.

### Frontend screens

- [ ] Expense overview.
- [ ] Expense categories.
- [ ] Create and edit expense.
- [ ] Expense detail.
- [ ] Mark expense as paid.
- [ ] Cancel and replace expense.

### Tests

- [ ] Expense belongs to the active workspace.
- [ ] Project-linked expense references a project in that workspace.
- [ ] Supplied client matches the project's client.
- [ ] Paid expenses cannot be edited.
- [ ] Cancellation preserves history.
- [ ] Financial totals use decimal-safe calculations.

### Deliverables

A workspace can record expenses, categorize them, link them to projects where appropriate and track payment state.

### Exit criteria

Expense workflows and financial permission tests pass.

---

## Phase 8: Dashboard, analytics, notifications, reports and attachments

**Status:** Not started.

**Dependency:** Core modules required by each dashboard and report metric.

### Objectives

Provide an operational overview and supporting platform capabilities.

### Dashboard and analytics tasks

- [ ] Define dashboard metric calculations.
- [ ] Implement workspace dashboard summary endpoint.
- [ ] Implement recent activity endpoint.
- [ ] Apply role-based metric visibility.
- [ ] Build responsive dashboard cards and charts.
- [ ] Validate totals against underlying source records.

### Notifications tasks

- [ ] Implement Notification model.
- [ ] Implement notification creation service.
- [ ] Implement user notification list and unread count.
- [ ] Implement mark-read and mark-all-read operations.
- [ ] Enforce recipient and workspace visibility.
- [ ] Connect notifications to approved business events.

### Reports and exports tasks

- [ ] Implement financial summary report.
- [ ] Implement invoice report.
- [ ] Implement expense report.
- [ ] Implement project report.
- [ ] Add date-range filters.
- [ ] Enforce role and workspace permissions.
- [ ] Implement approved export formats and safe export delivery.

### Attachment tasks

- [ ] Select and configure S3-compatible storage provider.
- [ ] Implement upload-intent flow.
- [ ] Implement signed upload URL generation.
- [ ] Implement upload completion verification.
- [ ] Implement private attachment metadata.
- [ ] Implement authorized signed download URL generation.
- [ ] Implement attachment removal and retention behaviour.
- [ ] Validate file size, file type and resource access.

### Audit log tasks

- [ ] Implement append-only audit log service.
- [ ] Record important actions across business modules.
- [ ] Implement permitted audit log listing and detail.
- [ ] Ensure no API update or delete operation exists for audit records.

### Frontend screens

- [ ] Workspace dashboard.
- [ ] Charts and recent activity.
- [ ] Notification inbox and read state.
- [ ] Reports and filters.
- [ ] Export controls.
- [ ] Attachment upload and file listing.
- [ ] Authorized audit log viewer.

### Tests

- [ ] Dashboard values match source records.
- [ ] Financial metrics respect role permissions.
- [ ] Notifications are visible only to their intended recipients.
- [ ] Reports cannot cross workspace boundaries.
- [ ] Upload and download authorization is enforced.
- [ ] Expired signed URLs and completion tokens are rejected.
- [ ] Audit logs remain append-only.

### Deliverables

The platform has its operational dashboard, notification inbox, reports, private attachments and audit history.

### Exit criteria

Dashboard and report calculations are verified, access controls pass and file workflows do not expose private storage objects.

---

## Phase 9: Integration, quality assurance and security hardening

**Status:** Not started.

**Dependency:** Core application modules are implemented.

### Objectives

Validate complete user journeys and prepare the application for a controlled production release.

### Integration tasks

- [ ] Verify frontend-to-backend integration for every module.
- [ ] Verify Better Auth session behaviour across the deployed frontend and backend origins.
- [ ] Verify CORS, cookies and CSRF protections.
- [ ] Verify all route contracts against API documentation.
- [ ] Verify database migrations from a clean database.
- [ ] Verify seed data and local development instructions.
- [ ] Verify email delivery and retry behaviour.
- [ ] Verify file storage behaviour and failure handling.
- [ ] Verify idempotency and transaction boundaries.

### Quality assurance tasks

- [ ] Run unit tests.
- [ ] Run API integration tests.
- [ ] Run Playwright end-to-end tests.
- [ ] Test all role permissions.
- [ ] Test tenant isolation and RLS.
- [ ] Test invalid, expired and replayed tokens.
- [ ] Test financial edge cases and concurrent requests.
- [ ] Test pagination, filtering and validation limits.
- [ ] Test responsive layouts and common browser sizes.
- [ ] Test loading, empty, success and error states.
- [ ] Perform accessibility and keyboard-navigation checks.
- [ ] Review application logs for sensitive data leakage.

### Security review

- [ ] Review dependency vulnerabilities.
- [ ] Review secrets and environment configuration.
- [ ] Review authentication and session settings.
- [ ] Review authorization middleware and service checks.
- [ ] Review tenant-aware queries and RLS policies.
- [ ] Review upload and download controls.
- [ ] Review rate limits and public endpoints.
- [ ] Review error messages and information disclosure.
- [ ] Verify database backup and recovery plan.

### Deliverables

A tested release candidate with documented known limitations and no unresolved critical security or data-integrity defects.

### Exit criteria

All release-blocking tests pass, critical defects are resolved and operational deployment requirements are documented.

---

## Phase 10: Deployment and initial release

**Status:** Not started.

**Dependency:** Phase 9.

### Objectives

Deploy the production application and verify its operation using production configuration.

### Infrastructure tasks

- [ ] Create production PostgreSQL database on the selected Neon project.
- [ ] Configure production backend service on Render.
- [ ] Configure production frontend on Vercel.
- [ ] Configure production environment variables and secrets.
- [ ] Configure trusted origins, cookies, CORS and HTTPS.
- [ ] Configure email provider.
- [ ] Configure private object storage.
- [ ] Run reviewed production migrations.
- [ ] Configure database backup and recovery procedures.
- [ ] Configure application health checks and logs.
- [ ] Configure error monitoring and basic service monitoring.
- [ ] Verify custom domains if selected.

### Release tasks

- [ ] Run production smoke tests.
- [ ] Test sign-up, sign-in and sign-out.
- [ ] Test workspace creation and switching.
- [ ] Test a representative client-to-project workflow.
- [ ] Test quotation acceptance and invoice conversion.
- [ ] Test payment and expense workflows.
- [ ] Test file upload and download permissions.
- [ ] Verify backup and recovery readiness.
- [ ] Publish release notes and known limitations.
- [ ] Tag the initial release in Git.

### Deliverables

A deployed ClientFlow initial release with verified core workflows and operational documentation.

### Exit criteria

Production smoke tests pass, critical integrations work and recovery procedures are available.

---

## 5. Milestone summary

| Milestone | Completion outcome | Depends on |
|---|---|---|
| M0: Design baseline | Requirements and design documents ready | Planning |
| M1: Application foundation | Frontend, backend and database development environment works | M0 |
| M2: Secure workspace foundation | Authentication, memberships, RBAC and tenant isolation work | M1 |
| M3: Business records | Clients and services work | M2 |
| M4: Project delivery | Projects, members and tasks work | M3 |
| M5: Quotation workflow | Revisions and secure acceptance work | M3 |
| M6: Financial workflow | Invoices, payments and reversals work | M5 |
| M7: Expense workflow | Expense management works | M2 |
| M8: Operational capabilities | Dashboard, notifications, reports, files and audit logs work | Core modules |
| M9: Release candidate | Integration and security tests pass | M3-M8 |
| M10: Initial release | Production deployment and smoke tests pass | M9 |

The phases are a dependency-aware sequence, not a requirement that every task must be completed in one uninterrupted block. For example, expense management can proceed independently after the workspace foundation, while dashboard metrics should be implemented only after their source modules are stable.

---

## 6. Suggested implementation order

The recommended practical order is:

1. Repository and application foundation.
2. Database schema and migrations.
3. Better Auth integration.
4. Workspace creation, memberships and invitations.
5. Tenant isolation, RLS and role enforcement.
6. Clients and services.
7. Projects and tasks.
8. Quotations and revision acceptance.
9. Invoices and payments.
10. Expenses.
11. Dashboard and reports.
12. Notifications, attachments and audit logs.
13. Integration testing and security hardening.
14. Production deployment.

Security foundations are deliberately placed before business data. Financial modules are placed after quotation and revision rules are stable.

---

## 7. Definition of done

A feature or phase is complete only when all applicable conditions are satisfied:

- [ ] Requirements and expected behaviour are clear.
- [ ] API contract is documented.
- [ ] Database changes and migrations are reviewed.
- [ ] Backend validation and business rules are implemented.
- [ ] Authentication and authorization are enforced server-side.
- [ ] Workspace isolation is verified.
- [ ] Frontend screens include loading, empty, success and error states.
- [ ] Unit and integration tests pass.
- [ ] Relevant end-to-end tests pass.
- [ ] Audit events are added for important business changes.
- [ ] Documentation reflects the implementation.
- [ ] Changes are committed and pushed to GitHub.
- [ ] No unresolved critical defect remains.

A feature can be marked partially complete when implementation is in progress, but it must not be presented as finished until the applicable completion criteria are met.

---

## 8. Project tracking conventions

Use GitHub issues or an equivalent task tracker to manage individual implementation tasks.

### 8.1 Suggested task statuses

| Status | Meaning |
|---|---|
| BACKLOG | Planned but not started |
| READY | Requirements and dependencies are clear |
| IN_PROGRESS | Currently being implemented |
| IN_REVIEW | Implementation is awaiting review or verification |
| BLOCKED | Waiting for a dependency or decision |
| DONE | Acceptance criteria and tests are satisfied |

### 8.2 Suggested priority levels

- **CRITICAL:** Security, tenant isolation, data loss or financial correctness.
- **HIGH:** Required for a complete core workflow.
- **MEDIUM:** Important supporting capability.
- **LOW:** Refinement that does not block the initial release.

### 8.3 Git workflow

- Use small, descriptive commits.
- Keep the main branch in a working state.
- Use feature branches for larger changes where practical.
- Do not commit secrets, credentials, private keys or production data.
- Review migration files before applying them to shared or production databases.
- Update documentation when implementation decisions change.

Suggested commit message examples:

```text
chore: initialize ClientFlow backend
feat: integrate Better Auth
feat: add workspace membership management
feat: implement client management API
test: add tenant isolation integration tests
docs: update API contract for invoice payments
```

---

## 9. Risks and dependencies

| Risk or dependency | Potential impact | Planned response |
|---|---|---|
| Better Auth schema or version mismatch | Authentication and migration rework | Confirm version and generated schema before finalizing migrations |
| Tenant isolation mistakes | Cross-workspace data exposure | Centralize workspace context, use composite constraints and test RLS |
| Incomplete role enforcement | Unauthorized business actions | Maintain centralized permission checks and role-based integration tests |
| Financial precision errors | Incorrect invoices, payments or reports | Use decimal strings at API boundaries and decimal-safe server calculations |
| Duplicate financial operations | Duplicate invoices or payments | Use database constraints, transactions and idempotency |
| External email failures | Invitations or documents may not be delivered | Use retryable jobs or an outbox pattern |
| File storage misconfiguration | Unauthorized file exposure or lost uploads | Use private storage and short-lived signed URLs |
| API and database design drift | Rework and inconsistent behaviour | Update related design documents when decisions change |
| Deployment configuration differences | Authentication, CORS or cookie failures | Test production-like configuration before release |
| Scope expansion | Delayed initial release | Require explicit approval for changes to the SRS scope |

---

## 10. Out of scope for the initial release

The following remain outside the initial release unless the SRS is formally revised:

- Native Android or iOS applications.
- Payroll and employee attendance.
- Full accounting and tax filing.
- Inventory and procurement management.
- Bank reconciliation.
- Public client portal.
- Automated payment gateway collection.
- AI-powered recommendations.
- Automatic multi-currency conversion.

These features may be considered for later releases after the initial platform is stable.

---

## 11. Release strategy

The initial release should prioritize complete, dependable workflows over a large number of partially implemented features.

The minimum release should demonstrate:

1. A user can register and create a workspace.
2. Workspace members can be invited and assigned permitted roles.
3. Users cannot access another workspace's records without authorization.
4. A workspace can manage clients and services.
5. A client can be connected to projects and tasks.
6. A quotation can be prepared, revised and accepted securely.
7. An accepted quotation revision can generate one invoice.
8. Invoice payments can be recorded and reversed safely.
9. Expenses can be recorded and tracked.
10. Users can view permitted dashboard information and reports.
11. Attachments are private and access-controlled.
12. Important business actions are recorded in audit logs.

The release must also meet the security, data integrity, usability and operational requirements in the SRS.

---

## 12. Approval and change control

This roadmap is the initial development plan for ClientFlow. It may be refined as technical implementation reveals new dependencies or constraints.

Changes to product scope must be reviewed against the SRS. Changes to system structure must be reflected in the Architecture document. Changes to data models and constraints must be reflected in Database Design. Changes to API routes or payloads must be reflected in API Documentation.

A roadmap change does not by itself authorize a product scope change.
