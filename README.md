# ACMS proof of concept

Browser screens and Spring Boot REST APIs for a synthetic Anti-Corruption Bureau case-management demonstration. The
implementation follows the 14 modules in the RFP and uses the user's request for Spring Boot in place of the FastAPI
backend suggested by the roadmap.

## Run locally

Requires Java 21 and Maven. From `backend/`:

```powershell
mvn spring-boot:run
```

Open `http://localhost:8080`. The application keeps demo records in memory; restarting it resets case changes and audit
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
