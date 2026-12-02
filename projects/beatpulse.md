# BeatPulse — Workforce Management Platform

**Paid client project · Business workflow automation · System architecture · AI-assisted engineering**

**Status:** Deployed and used in a real business. Production source code, dashboard access and business data remain private.

## Business context

BeatPulse was designed for the day-to-day operations of a distribution business. Its purpose is to centralize employee attendance, shifts, payroll, leave, shop assignments and field visits in one system, with different workflows for administrators, accountants and field employees.

The solution provides a responsive administrative website and native Android application backed by a shared authenticated API and PostgreSQL database.

## Requirements and design constraints

- Support attendance, shift rules, payroll and approval workflows.
- Provide visibility into assigned shops and field visits.
- Enforce permissions for different user roles and record ownership.
- Support selected field tasks under intermittent connectivity.
- Protect employee information, location records and private evidence.
- Keep operational decisions consistent across web and Android clients.

## My role and AI-assisted implementation

I conceived the product, defined business requirements and workflows, directed the architecture and made key technical decisions. OpenAI Codex generated the implementation code under my direction, rather than me writing the code manually.

The project demonstrates my experience with AI-assisted software delivery and translating business requirements into an application. BeatPulse itself does not embed an LLM or provide generative AI features.

## Operational workflows

| Workflow              | Capabilities                                                                                    |
| --------------------- | ----------------------------------------------------------------------------------------------- |
| Attendance and shifts | Punch-in/out, shift rules, corrections, automated shift closure, geofence-related checks        |
| Payroll and leave     | Salary and incentive calculations, reviewed settlements, leave requests, holiday policies       |
| Field operations      | Shop assignments, recurring schedules, visits, GPS verification, photo-based review when needed |
| Role-based workspaces | Administrator, accountant and field employee views and permissions                              |
| Live updates          | Private change notifications followed by authorized API reloads                                 |
| Offline support       | Encrypted local queues for supported field tasks; attendance requires an online server decision |
| Reporting and audit   | Exports, operational history and review trails                                                  |

## System architecture

<img src="../assets/architecture-beatpulse.svg" alt="BeatPulse architecture" width="760" />



BeatPulse uses a **serverless modular monolith**, not independently deployed microservices.

1. Web and Android clients communicate with a shared Node.js HTTPS/JSON API deployed on Vercel.
2. The API checks identity, permissions and business rules before performing authorized operations.
3. Domain modules coordinate transactional work in Supabase PostgreSQL, including SQL functions for sensitive multi-record operations.
4. Supabase Auth handles identity, private Storage holds authorized files and private Realtime channels signal changes without broadcasting sensitive records.
5. Scheduled jobs handle recurring maintenance. Supported offline operations are queued locally and reconciled against server decisions.

## Engineering decisions and trade-offs

| Decision                           | Rationale                                                                   |
| ---------------------------------- | --------------------------------------------------------------------------- |
| Shared backend                     | Consistent business rules across both clients                               |
| PostgreSQL as source of truth      | Authoritative records and transactional decisions                           |
| Serverless modular monolith        | Modular code without independently deployed services                        |
| Native Android with Java and Views | Native client implementation suited to the target device constraints        |
| Private change notifications       | Clients reload authorized records instead of broadcasting sensitive data    |
| Server-authoritative attendance    | Offline work does not automatically become an accepted business transaction |
| Backend/database permission checks | Access control is not dependent on hiding UI elements                       |

## Technology stack

| Layer                               | Technology                                                          |
| ----------------------------------- | ------------------------------------------------------------------- |
| Native Android                      | Java 17, Android Views, AndroidX, Material Components               |
| Android networking and device tasks | OkHttp, WorkManager, Google Fused Location Provider                 |
| Web                                 | HTML, CSS, vanilla JavaScript ES modules, service worker, IndexedDB |
| Maps                                | Leaflet, OpenStreetMap                                              |
| Backend                             | Node.js, HTTPS/JSON APIs, Vercel Functions                          |
| Production database                 | Supabase PostgreSQL, SQL/PLpgSQL, PostgREST RPC                     |
| Identity, files and live updates    | Supabase Auth, private Storage, Realtime                            |
| Scheduling                          | PostgreSQL pg_cron, Vercel scheduled maintenance                    |
| Local development                   | Node.js, SQLite                                                     |
| Quality and testing                 | Node test runner, JUnit, Robolectric, PGlite, ESLint, Gradle        |

## Security and operational reliability

The documented architecture includes role- and ownership-aware access checks at the backend/database boundary, authenticated APIs, private evidence storage, transactional database operations, encrypted local queues and server-side reconciliation. Auditing and guarded business transitions are important design constraints.

These are documented system capabilities, not an independent security audit or certification.

## Deployment and operational delivery

The web and Android clients share a deployed Vercel API and Supabase production database. Compatible backend improvements can be deployed independently of Android APK releases. The project includes architecture, deployment and handoff documentation and automated validation checks.

## Testing and validation

The project uses automated backend, web, database and Android checks alongside release validation. Device-specific behavior, including GPS accuracy, network reliability and background restrictions, also requires physical-device testing.

A key engineering lesson is the importance of consistent behavior across two clients, intermittent connectivity and business-critical state changes when using AI-assisted implementation.

## Business value

The platform consolidates attendance, payroll, leave, approvals and field-work records in one application, providing administrative visibility and supporting GPS-based field-work verification. It is deployed and used in a real business.

No quantitative time-saving, cost-reduction or adoption claims are made here because verified measurements have not been supplied.

## Availability and privacy

This public case study intentionally excludes the private source repository, production dashboard, Android installer, credentials, employee data, GPS records and internal operational documents.

[← Back to GitHub profile](../README.md)
