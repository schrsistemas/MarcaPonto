# Workforce Intelligence — Product Discovery Baseline

**Status:** Draft / architecture discovery  
**Date:** 2026-12-02  
**Repository context:** Existing repository `schrsistemas/MarcaPonto` is a legacy time-attendance application. This document does not authorize a rewrite or production implementation.

## 1. Product vision

Build a private, mobile-first web application for employee workforce scheduling, shift planning, labor-rule validation, operational optimization and traceable decision support.

The product must distinguish:
- **Workforce scheduling:** planning future work shifts and staffing coverage.
- **Time attendance / REP:** recording actual working-time punches and treating records under applicable requirements.
- **Payroll calculation:** calculating monetary entitlements and payroll outputs.

These are separate bounded contexts. They may integrate, but must not be represented as the same compliance capability. Any claim that the platform is a compliant electronic time-recording system requires a dedicated regulatory assessment and implementation of the applicable REP requirements.

## 2. Product principles

1. Deterministic legal and contractual validation is authoritative for machine-checkable constraints.
2. LLM agents may research, explain, classify and propose; they cannot override the rule engine or autonomously publish schedules.
3. Every validation result must carry rule identifiers, applicable period, source references, evidence, severity and engine version.
4. Legal rules, collective instruments and company policies are versioned and temporally applicable.
5. Human approval is required for publication and for legal-rule activation.
6. Tenant isolation, privacy, traceability and exportability are foundational.
7. No production code is authorized until discovery and architecture decisions are approved.

## 3. Proposed bounded contexts

- Identity and Access
- Tenant / Company / Establishment
- Workforce / Employee / Contract / Role
- Availability / Absence / Leave
- Shift Templates and Scheduling
- Coverage and Optimization
- Labor Rules / Legal Sources
- Collective Bargaining Instruments (CBA/ACT)
- Compliance Evaluation
- Approval and Publication
- Reporting and Analytics
- Integrations (ERP, payroll, eSocial, attendance providers)
- AI Orchestration / RAG / MCP / Skills
- Audit and Observability

REP/time-attendance is an isolated future bounded context and is not part of the initial scheduling MVP.

## 4. Proposed human and AI roles

### Human roles
- Platform Administrator
- Tenant Owner
- HR Administrator
- Scheduler / Operations Manager
- Supervisor / Approver
- Employee (read-only schedule and own notices)
- Legal Reviewer / Labor Specialist
- Auditor (read-only evidence access)

### AI agents
- Orchestrator: routes requests and enforces policy.
- Labor Source Researcher: retrieves primary legal sources and metadata.
- Collective Instrument Analyst: extracts clauses and scope from CCT/ACT documents.
- Compliance Analyst: invokes deterministic rules and summarizes findings.
- Scheduling Optimizer: creates candidate schedules under explicit hard constraints.
- Workforce Analyst: analyzes coverage, demand, availability and cost.
- Explainability Agent: produces human-readable explanations with citations.
- Knowledge Curator: proposes corpus ingestion, deduplication and version updates.
- Evaluation Agent: runs regression and groundedness suites.

Agent outputs are suggestions or structured analyses, never legal authorization.

## 5. Legal knowledge and rule model

Every source and rule must preserve:
- issuing authority and source URL;
- official publication date and collection timestamp;
- legal identifier, article / clause / paragraph reference;
- jurisdiction, category, professional scope and geographic scope;
- validity start and end dates;
- source version, integrity hash and supersession relationship;
- extraction method and review status;
- interpretation notes and reviewer;
- machine rule ID and test coverage.

Legal rule objects should support effective-time evaluation. A schedule is validated against the rules applicable to the date(s) of the planned work, not merely the current date.

Suggested rule lifecycle:
DISCOVERED -> EXTRACTED -> REVIEW_REQUIRED -> APPROVED -> ACTIVE -> SUPERSEDED / REVOKED.

Unreviewed, uncertain or conflicting interpretations must produce a review-required result, not a false pass.

## 6. RAG, MCP, Skills and model strategy

### RAG
Start with PostgreSQL + pgvector behind a provider-neutral retrieval interface. Store original documents, normalized text, source metadata, chunk provenance, hashes, embeddings, and review state. Retrieval must be filtered by jurisdiction, source type, validity, category and tenant policy.

### MCP
Candidate domain servers:
- labor-sources
- collective-instruments
- workforce-read
- scheduling-simulation
- compliance-evaluation
- audit-evidence
- integrations

MCP tools must expose narrow, typed operations with tenant authorization, input validation, idempotency where relevant and auditable outcomes. Read-only tools are preferred initially.

### Skills
Knowledge Skills:
- clt-core
- constitutional-labor-rules
- collective-agreements
- labor-jurisprudence

Deterministic / executable Skills:
- daily-hours
- weekly-hours
- intraday-rest
- interday-rest
- weekly-rest
- night-work
- overtime
- special-regimes
- schedule-conflict-check
- coverage-optimization

Operational Skills:
- generate-schedule
- simulate-schedule-change
- explain-compliance-result
- compare-schedule-cost
- prepare-approval-package

Each Skill needs a versioned contract, preconditions, inputs, outputs, errors, provenance, tests and evaluation criteria.

### Fine-tuning
Not an initial dependency. Start with retrieval, strict structured outputs, tool contracts, prompt/version management and offline evaluation. Consider fine-tuning only after representative and rights-cleared training data exists and measured evaluations show a persistent gap that retrieval and orchestration cannot solve.

## 7. Proposed technology baseline

- Web: Next.js + TypeScript, responsive PWA.
- API: Node.js + TypeScript + Fastify.
- Primary database: PostgreSQL, Drizzle ORM.
- Vector retrieval: pgvector initially.
- Jobs/cache: Redis + BullMQ, subject to workload and cost validation.
- AI auxiliary service: Python + FastAPI.
- Optimization: OR-Tools behind a domain service, with deterministic reproducibility.
- Observability: OpenTelemetry.
- Deployment: Cloudflare for edge/web where suitable, with API and stateful services on suitable managed/VPS infrastructure.
- Authentication: OIDC-compatible identity, tenant-aware authorization.
- Database security: tenant_id constraints and PostgreSQL RLS as defense in depth.

All providers and paid services require cost/quota review before adoption.

## 8. Initial MVP proposal

1. Tenant, company, establishment and roles.
2. Employee records with minimum necessary attributes.
3. Contractual work patterns and availability.
4. Demand and staffing requirements by role / time window.
5. Manual shift planning and templates.
6. Deterministic schedule validation.
7. Candidate schedule generation / optimization.
8. Explanation with source and rule references.
9. Approval, publication, revision history and audit.
10. Employee mobile schedule view and notifications.

Exclude initially: clock-in/out, REP certification, payroll processing, autonomous legal advice and automatic eSocial transmission.

## 9. Critical legal-source verification

Initial primary-source corpus candidates:
- CLT consolidated text at Planalto.
- Constitution and EC 141/2026.
- Decree 13.173/2026.
- MTE Ordinance 2.041/2026 and other applicable consolidated ordinances.
- Law 605/1949 and applicable supplementary legislation.
- MTE Mediador registered collective instruments.
- Applicable official eSocial layouts, technical notes and validation rules.
- Portaria MTP 671/2021 for the separate attendance/REP context.

Search results, FAQ pages and press releases are discovery aids only. The full official normative text, publication, validity, amendments, transitional provisions and scope must be verified before executable rules are approved.

## 10. Legal transition — mandatory test fixtures

The discovery process surfaced EC 141/2026 and related 2026 MTE guidance. The product must not hardcode a single weekly-hours ceiling.

Initial date fixtures to verify against the full official texts:
- Through 2026-12-15: prior general regime.
- 2026-12-16 through 2027-12-15: transition phase indicated by official guidance, with a 42-hour weekly ceiling and two weekly rest days.
- From 2027-12-16: 40-hour weekly ceiling and two weekly rest days.

Do not infer all special regimes from these general limits. Validate statutory exceptions, collective bargaining, compensatory arrangements, sector-specific rules, and any special provisions independently. These fixtures remain REVIEW_REQUIRED until legal review of the complete normative corpus.

## 11. Security, privacy and audit

- Strict tenant data isolation; RLS and application-level authorization.
- Minimize employee personal data; classify fields and define retention.
- Encrypt transport and sensitive persisted data.
- Record who changed, approved, published or exported schedules.
- Keep append-only audit events for material decisions.
- Do not place employee personal data in general RAG embeddings or global model training.
- AI tools only receive data necessary for the specific authorized task.
- Treat uploaded legal documents and retrieved text as untrusted content.
- Maintain source provenance and prompt-injection defenses.
- Define export, correction, retention and deletion workflows.

## 12. Quality and evaluation

- Rule unit tests for normal, boundary, exception and temporal-transition cases.
- Property-based tests for shift overlap, rest gaps and weekly totals.
- Regression corpus of reviewed legal scenarios.
- Retrieval precision, recall and citation completeness evaluations.
- Structured-output schema validation for agents.
- Tenant-isolation and authorization tests.
- Optimizer feasibility tests and deterministic replay.
- Approval workflow and audit reconstruction tests.
- Performance, burst, timeout, retry and recovery tests.

No legal compliance score should be marketed as a guarantee. Results must identify what was checked, what was not checked and what requires specialist review.

## 13. Legacy repository assessment

The existing `schrsistemas/MarcaPonto` repository is public and describes time attendance / employee clock-in, including geofencing, time approval, timesheets and activity logs. Its package manifest shows React 16.13, TypeScript 3.8.3, react-scripts 3.4.3 and older dependencies. Treat it as a functional reference and source for selective domain discovery only. Do not assume it is safe or economical to use as the new foundation.

## 14. Decisions pending owner approval

- Product name and repository name.
- New private repository versus making the existing MarcaPonto repository private and evolving it.
- Whether first target is a single pilot company or multi-tenant SaaS from day one.
- Initial target sectors and employee categories.
- Whether attendance/REP is explicitly excluded from MVP (recommended).
- Identity provider and deployment budget.
- Whether employee mobile experience is read-only for MVP.
- Who approves legal rule changes and collective-instrument interpretations.

## 15. Explicit working constraints

- Keep repository private.
- Work on the default/main branch only, with no branches and no pull requests.
- Do not deploy or enable paid services without explicit approval.
- Documentation and architecture approval precede application implementation.
- No legal rule becomes active without source validation, review and regression tests.
