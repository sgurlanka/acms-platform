# ACMS proof of concept

Browser screens and Spring Boot REST APIs for a synthetic Anti-Corruption Bureau case-management demonstration. The
implementation follows the 14 modules in the RFP and uses the user's request for Spring Boot in place of the FastAPI
backend suggested by the roadmap.

## Run locally

Requires Java 21 and Maven. From `backend/`:

```powershell
mvn spring-boot:run
```

Open `http://localhost:8080/acms`. The application keeps demo records in memory; restarting it resets case changes and audit
activity. No external database, LLM, identity provider or government service is contacted.

## Screens and API coverage

| RFP module                             | Screen                                                          | Main API routes                                    |
|----------------------------------------|-----------------------------------------------------------------|----------------------------------------------------|
| 1 Case registration                    | Case register, dynamic six-category registration, record detail | `GET/POST /api/cases`, `GET/PATCH /api/cases/{id}` |
| 2 Investigation workflow               | Ten-step lifecycle, stage update, escalation preview            | `GET /api/workflow`, `POST /api/cases/{id}/stage`  |
| 3 Real-time MIS                        | Overview and report catalogue                                   | `GET /api/dashboard`, `GET/POST /api/reports`      |
| 4 Decision dashboards                  | Case trends, categories, unit distribution                      | `GET /api/dashboard`                               |
| 5 AI document search                   | Document repository and search answer with source references    | `GET /api/documents`, `POST /api/ai/search`        |
| 6 AI data analytics                    | Question and database-derived demo metrics                      | `POST /api/ai/analytics`                           |
| 7 Unique and periodical reporting      | Weekly, monthly, quarterly templates                            | `GET /api/reports`, `POST /api/reports/run`        |
| 8 Data migration                       | Mapping and validation preview                                  | `POST /api/migration/validate`                     |
| 9 Crime, SB, Reporting, RPC sections   | Case categories, discreet enquiry, reports and RPC template     | `GET /api/cases`, `GET /api/reports`               |
| 10 Procedural digitization             | Full complaint-to-judgement stage path                          | `GET /api/workflow`, `POST /api/cases/{id}/stage`  |
| 11 Cross-cutting capabilities          | Role switch, locale selector, responsive screens, access view   | `POST /api/auth/login`, `GET /api/admin/users`     |
| 12 Deployment, security and compliance | Security-control status and audit view                          | `GET /api/audit`, `GET /api/health`                |
| 13 Training and support                | Training plan and handover checklist                            | `GET /api/training`                                |
| 14 Deliverables                        | Handover checklist and source project                           | `GET /api/training`                                |

## Login and authorization

The browser opens on a username/password sign-in page. Passwords are checked against BCrypt hashes in `iam.users.password_hash`. A successful login creates a random opaque session token; only its SHA-256 hash is stored in PostgreSQL. The raw token is returned only as an HttpOnly, SameSite=Strict cookie. Sessions expire after the configured duration and logout revokes the session row.

Every `/api/**` route except health, login, and logout requires a valid session. Permissions come from the session role through `iam.user_roles`, `iam.roles`, `iam.role_permissions`, and `iam.permissions`. Case lists, dashboards, workflow records, documents, AI retrieval, and case changes are restricted to the user's active `iam.user_jurisdictions`. DG receives bureau-wide case scope. Inspector / IO is additionally limited to cases with an active assignment to that user. Chroma search applies a server-built case-number filter from that same authorization scope before retrieval.

### RFP role matrix

| Role | Scope | Main permissions |
|---|---|---|
| DG | Bureau-wide | Dashboard, case/workflow/document read, semantic search, AI drafts and analytics, reports, user read, audit read |
| SP | Granted range and descendants | Dashboard, case create/update/read, workflow transitions, document search/drafts, analytics and reports |
| DSP | Granted district/unit and descendants | Dashboard, case create/update/read, workflow transitions, document search/drafts, analytics and reports |
| Inspector / IO | Assigned cases in granted unit | Case registration/update, workflow transitions, document search/drafts, reports; cannot reassign a case to another officer |
| Administrator | Platform administration, no automatic case access | User/role visibility and management permission, audit view, agent management/run, migration validation, document reindex |

### Tables

The base schema already includes these authentication and authorization tables:

| Table | Purpose |
|---|---|
| `iam.users` | Account identity, active flag, home unit, last login, and BCrypt `password_hash` |
| `iam.roles` | Named roles such as DG, SP, DSP, Inspector / IO, and Administrator |
| `iam.permissions` | Permission codes bound to resources/actions |
| `iam.user_roles` | User-to-role grants, validity period, and granting officer |
| `iam.role_permissions` | Role-to-permission grant matrix |
| `iam.user_jurisdictions` | Unit-only or descendant-unit data scope |
| `iam.auth_events` | Successful/failed sign-ins and provider history; also used for sign-in throttling |
| `audit.events` | User-attributed case and AI activity audit entries |

## Dynamic API behavior

- `GET /api/meta` loads active case types, stages, units, users, and departments from PostgreSQL.
- `GET /api/cases`, `GET /api/cases/{caseNo}`, and `GET /api/dashboard` query live case, assignment, reference, and lifecycle tables.
- `POST /api/cases` inserts a case and links a known complaint, assignment, current workflow stage, workflow event, and audit event. `PATCH /api/cases/{caseNo}` updates case fields and assignments.
- `POST /api/cases/{caseNo}/stage` updates the case, closes the previous active stage, records the new stage and event, and records an audit event. Judgement closes the case.
- `GET /api/documents` reads document/version/chunk metadata from PostgreSQL.
- `POST /api/ai/reindex` embeds existing non-empty `docs.text_chunks` with the configured Ollama embedding model and writes them to Chroma.
- `POST /api/ai/search` retrieves passages from Chroma and sends only those passages plus the question to the configured Ollama chat model. The response includes source metadata from retrieved chunks.
- `POST /api/ai/analytics` computes aggregates from PostgreSQL first, then asks Ollama to explain only those results.
- `POST /api/ai/draft` builds a review-required draft from one PostgreSQL case record using Ollama.
- Agent configuration and interactions, report runs, migration previews, login events, and audit views now use their corresponding PostgreSQL tables.

## Data and local service notes

The supplied mock SQL deliberately inserts synthetic generic records, including placeholder `DEMO_*` case types, before the six named ACMS case types. The UI lists the six named categories for new registrations and displays the actual joined category value for existing database rows. If the seed script has not been run after the schema, run it before starting the application.

The provided AI YAML has PostgreSQL commented out, so this app enables JDBC with `DB_URL`, `DB_USERNAME`, and `DB_PASSWORD`. It retains the AI service's Ollama models and Chroma port/collection. Keep all services on loopback for local development.

## Demo boundaries

This is a reviewable functional POC, not a production ACMS. It demonstrates navigation, synthetic data, case
registration and updates, lifecycle transitions, basic dashboard aggregation, report previews, agent configuration,
migration validation previews and activity logging. File storage/upload, PDF/XLSX exports, database persistence,
cryptographic audit immutability, encryption, real RBAC enforcement, OTP/Aadhaar/SSO, Telugu translations, geospatial
maps, OCR, scheduled jobs and live government integrations need production services and deployment work. AI routes are
deterministic demo responses; connect the approved self-hosted LLM, embeddings/vector index and document permissions
before describing them as semantic or generative AI.

Use synthetic data only. The RFP's hardware, CERT-In security audit, GIGW compliance, support and go-live requirements
are deployment and acceptance work; this POC does not claim those certifications or services.
