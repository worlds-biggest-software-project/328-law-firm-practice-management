# Law Firm Practice Management — Phased Development Plan

> Project: 328-law-firm-practice-management · Created: 2026-05-30
> Purpose: Provide sufficient detail for Claude Code (Opus) to implement each phase end-to-end.

This plan synthesises `research.md`, `features.md`, `standards.md`, `README.md`, and the three `data-model-suggestion-*.md` files. The schema follows **data-model-suggestion-1 (entity-centric normalized relational)** because the domain's non-negotiable requirement — IOLTA trust integrity under ABA Model Rule 1.15 — is best enforced at the database level with strict foreign keys. We additionally adopt the **append-only audit log** idea from suggestion-3 for tamper-evident compliance evidence, without paying the full CQRS/event-sourcing cost.

---

## Core Requirements (synthesised)

- **What it does:** An AI-native, open-source legal practice management platform covering matter management, time & billing, IOLTA trust accounting with continuous three-way reconciliation, court deadline calendaring, document management, and a secure client portal — deployable as SaaS or self-hosted.
- **Who uses it:** Solo attorneys, small/mid-size firm managing partners, litigation firms (court calendaring), corporate/transactional practices (LEDES e-billing), bookkeepers (trust compliance), and clients (portal).
- **Differentiators (AI-native):** passive time capture, continuous (not periodic) three-way trust reconciliation, AI court-document deadline extraction, AI invoice narratives, matter profitability forecasting at intake, and an MCP server exposing matter/billing/contact data to AI assistants — none of which has an open-source incumbent.
- **MVP scope** (from features.md "Must-have"): matters + linked entities; manual time/expense with batch invoicing; IOLTA trust accounting with three-way reconciliation; LEDES 1998B + XML 2.0 export with UTBMS codes; client portal (messaging + docs); calendar/deadline tracking with reminders.
- **Post-MVP** (v1.1 / backlog): passive AI time capture, workflow automation, document automation, AI court-document parser, integrated CRM/intake, QBO/Xero integration, AI invoice narratives, profitability forecasting, conflict-of-interest NLP, PACER/ECF integration, MCP server.
- **Deployment model:** Hybrid — multi-tenant SaaS and single-tenant self-hosted, both via Docker. Firm is the tenant boundary.
- **Integration surface:** LawPay/Stripe (payments), QuickBooks Online / Xero (accounting), Microsoft 365 / Google Workspace (email, calendar, OIDC SSO), PACER/CM-ECF (court data), DocuSign (e-signature), LLM provider (Anthropic/OpenAI), MCP.
- **Standards to implement:** LEDES 1998B / LEDES XML 2.0 (LEDES API v2 stretch); UTBMS task/activity/expense code sets; ABA Model Rule 1.15 trust separation + three-way reconciliation; OAuth 2.0 / OIDC; OpenAPI 3.1; JSON Schema; ISO 4217 currency; ISO 8601 dates (UTC); RFC 9457 Problem Details for errors; RFC 8288 web linking for pagination; RFC 7519 JWT; CloudEvents-style audit attributes; SOC 2 / ISO 27001 control affordances (MFA, encryption, audit log).

---

## Technology Decisions

| Concern | Choice | Rationale |
|---------|--------|-----------|
| Language | Python 3.12 | The product is AI-heavy (passive capture, court-doc parsing, narratives, profitability ML). Python has the strongest LLM/SDK and document-parsing ecosystem, and Pydantic gives rigorous schema validation for the compliance-critical data model. |
| API framework | FastAPI | Native async (needed for webhooks + long LLM calls), automatic **OpenAPI 3.1** generation (a stated standard), Pydantic v2 integration, and first-class dependency injection for the firm-tenant + RBAC guards. |
| ASGI server | Uvicorn behind Gunicorn | Standard production combo for FastAPI; Gunicorn manages worker lifecycle, Uvicorn provides the ASGI loop. |
| Database | PostgreSQL 16 | The normalized 27-table schema relies on FKs, `CHECK` constraints, `JSONB`, `TIMESTAMPTZ`, array columns, GIN indexes, and **range-partitioned audit_log** — all first-class in Postgres. Trust integrity must be enforced by the DB, not the app. `NUMERIC`/`BIGINT` cents avoid float rounding in money. |
| ORM / migrations | SQLAlchemy 2.0 (async) + Alembic | Mature async ORM; Alembic gives versioned, reviewable migrations required for an auditable schema. |
| Money representation | Integer cents (`BIGINT`) + `py-moneyed` for display | Eliminates floating-point errors in trust/billing math; ISO 4217 currency codes. |
| Task queue | Celery + Redis broker | Async workloads: webhook processing, LLM calls, LEDES generation, reminder dispatch, scheduled reconciliation, integration syncs. Redis doubles as cache + rate-limit store. |
| Scheduler | Celery Beat | Cron-style jobs: nightly reconciliation sweep, deadline reminder fan-out, OAuth token refresh, integration polling. |
| Frontend | Next.js 15 (App Router) + TypeScript + shadcn/ui + TanStack Query | Two surfaces (staff dashboard + client portal) from one codebase; SSR for fast dashboard load; shadcn/Tailwind for accessible components; TanStack Query for server-state + optimistic time entries. The platform is dashboard-first (per Clio UX research). |
| Auth | OAuth 2.0 / OIDC via Authlib (server) + JWT (RFC 7519) sessions; TOTP MFA | OIDC enables Microsoft Entra / Google Workspace SSO that firms mandate; MFA + JWT satisfy ABA technology-competence and SOC 2 controls. |
| LLM access | Anthropic Claude (primary) + provider-abstraction layer | Court-doc parsing, narratives, conflict NLP, profitability reasoning. Abstraction allows self-hosted firms to point at local/alternate models for privilege concerns. |
| Document parsing | `pdfplumber` + `python-docx` + Tesseract (OCR fallback) | Court filings arrive as PDF/DOCX; OCR handles scanned orders before LLM extraction. |
| Object storage | S3-compatible (AWS S3 / MinIO self-hosted) via `boto3` | Documents must live outside the DB; MinIO gives self-hosted parity. SHA-256 checksums + server-side encryption for privilege. |
| MCP server | `mcp` Python SDK | Exposes matter/billing/contact tools to AI assistants — a stated greenfield differentiator (no legal-PM incumbent). |
| Containerisation | Docker + docker-compose | Self-hosted target; compose wires Postgres, Redis, MinIO, API, worker, web. |
| Testing | pytest + pytest-asyncio + httpx.AsyncClient + Testcontainers (Postgres) + Playwright (e2e web) | Unit + mocked-integration + real-DB integration + browser e2e. Testcontainers spins a real Postgres so trust-integrity constraints are tested for real. |
| Code quality | Ruff (lint+format), mypy (strict), Bandit (security) | Single fast linter/formatter; strict typing on a money/compliance domain; Bandit for SOC 2 SAST. |
| Package manager | `uv` (Python), `pnpm` (web) | Fast, reproducible installs with lockfiles. |
| Error format | RFC 9457 Problem Details | Consistent machine-readable API errors, as recommended in standards.md. |
| Observability | structlog (JSON logs) + OpenTelemetry traces | Structured logs feed the audit/compliance story; OTel for performance. |

### Project Structure

```
law-firm-practice-management/
├── README.md
├── LICENSE
├── docker-compose.yml
├── docker-compose.prod.yml
├── .env.example
├── pyproject.toml                 # uv-managed; ruff, mypy, pytest config
├── alembic.ini
├── Makefile                       # dev/test/lint/migrate shortcuts
├── api/                           # FastAPI backend (Python)
│   ├── Dockerfile
│   ├── src/lfpm/
│   │   ├── main.py                # app factory, middleware, router mount
│   │   ├── config.py              # pydantic-settings, env vars
│   │   ├── db/
│   │   │   ├── session.py         # async engine, session factory
│   │   │   ├── base.py            # DeclarativeBase, mixins (TimestampMixin, FirmScopedMixin)
│   │   │   └── models/            # SQLAlchemy models, one module per domain
│   │   │       ├── firm.py  clients.py  matters.py  trust.py
│   │   │       ├── billing.py  documents.py  calendar.py
│   │   │       ├── workflow.py  conflicts.py  integrations.py  audit.py
│   │   ├── schemas/               # Pydantic request/response models per domain
│   │   ├── api/v1/                # routers per domain (matters.py, trust.py, ...)
│   │   ├── services/              # business logic (trust_ledger.py, reconciliation.py,
│   │   │                          #   ledes.py, billing.py, deadlines.py, conflicts.py)
│   │   ├── ai/                    # llm_client.py, time_capture.py, court_parser.py,
│   │   │                          #   narratives.py, profitability.py, conflict_nlp.py
│   │   ├── integrations/          # lawpay.py, quickbooks.py, xero.py, m365.py,
│   │   │                          #   google.py, pacer.py, docusign.py
│   │   ├── workers/               # celery_app.py, tasks/*.py, beat_schedule.py
│   │   ├── mcp/                   # mcp_server.py, tools.py
│   │   ├── auth/                  # oidc.py, jwt.py, mfa.py, rbac.py, deps.py
│   │   ├── core/                  # errors.py (RFC 9457), pagination.py, money.py,
│   │   │                          #   audit.py, storage.py, security.py
│   │   └── reference/             # utbms seed data, court_rules seed data
│   ├── migrations/                # Alembic versions
│   └── tests/
│       ├── unit/  integration/  e2e/  fixtures/
├── web/                           # Next.js frontend (TypeScript)
│   ├── Dockerfile
│   ├── package.json
│   └── src/
│       ├── app/(dashboard)/       # staff app: matters, time, billing, trust, calendar
│       ├── app/(portal)/          # client portal: messages, documents, invoices, pay
│       ├── components/ui/         # shadcn components
│       ├── lib/api-client.ts      # typed client generated from OpenAPI
│       └── lib/auth.ts
└── docs/
    ├── openapi.json               # generated
    └── architecture.md
```

The structure is grouped by concern (models, schemas, routers, services, ai, integrations) so every phase adds files without restructuring.

---

## Phase 1: Foundation — Project Skeleton, Config, DB Core, Auth, Tenancy

### Purpose
Establish the runnable backbone: container stack, config, database connectivity, the firm-as-tenant model, authentication, RBAC, the RFC 9457 error contract, and the append-only audit log. Every later phase depends on tenant scoping and audit logging being correct from day one. After this phase, a developer can register a firm, create staff, log in with MFA, and see every action recorded in `audit_log`.

### Tasks

#### 1.1 — Project scaffolding & container stack

**What:** Bootstrap the repo, dependency management, Docker stack, and tooling.

**Design:**
- `pyproject.toml` with `uv`; dependencies: fastapi, uvicorn[standard], gunicorn, sqlalchemy[asyncio], asyncpg, alembic, pydantic-settings, authlib, pyjwt, pyotp, celery, redis, boto3, structlog, httpx.
- `docker-compose.yml` services: `postgres:16`, `redis:7`, `minio`, `api`, `worker` (celery), `beat`, `web`. Healthchecks on postgres/redis. Named volumes for pg data and minio.
- `config.py` using `pydantic-settings`:
  ```python
  class Settings(BaseSettings):
      database_url: PostgresDsn
      redis_url: RedisDsn
      jwt_secret: SecretStr
      jwt_access_ttl_seconds: int = 900
      jwt_refresh_ttl_seconds: int = 1_209_600  # 14 days
      s3_endpoint: str; s3_bucket: str = "lfpm-documents"
      s3_access_key: SecretStr; s3_secret_key: SecretStr
      llm_provider: Literal["anthropic", "openai", "local"] = "anthropic"
      anthropic_api_key: SecretStr | None = None
      default_currency: str = "USD"          # ISO 4217
      environment: Literal["dev", "staging", "prod"] = "dev"
      multi_tenant: bool = True              # False for self-hosted single firm
      model_config = SettingsConfigDict(env_file=".env", env_prefix="LFPM_")
  ```
- `Makefile`: `dev`, `test`, `lint`, `typecheck`, `migrate`, `seed`.
- Ruff + mypy(strict) + Bandit configured in `pyproject.toml`.

**Testing:**
- `Unit: Settings loads from env with prefix LFPM_ → correct typed values, defaults applied`.
- `Unit: missing required LFPM_DATABASE_URL → ValidationError naming the field`.
- `Integration: docker compose up → /healthz returns 200 with {"status":"ok","db":"ok","redis":"ok"}`.
- `E2E (CI smoke): make lint && make typecheck exit 0 on the skeleton`.

#### 1.2 — Database core, base mixins, migrations

**What:** Async SQLAlchemy engine, declarative base, shared mixins, Alembic wiring.

**Design:**
- `db/session.py`: `create_async_engine(database_url, pool_pre_ping=True)`; `async_sessionmaker`; FastAPI dependency `get_session()` yielding a session inside a transaction.
- `db/base.py`:
  ```python
  class Base(DeclarativeBase): ...
  class TimestampMixin:
      created_at: Mapped[datetime] = mapped_column(server_default=func.now())
      updated_at: Mapped[datetime] = mapped_column(server_default=func.now(), onupdate=func.now())
  class FirmScopedMixin:
      firm_id: Mapped[UUID] = mapped_column(ForeignKey("firms.id"), index=True)
  ```
- All money columns are `BIGINT` named `*_cents`; all timestamps `TIMESTAMPTZ`; currency columns default `'USD'`.
- Alembic configured for async; `env.py` imports all models so autogenerate sees them.

**Testing:**
- `Integration (Testcontainers Postgres): run alembic upgrade head → all tables created, downgrade base → clean`.
- `Integration: TimestampMixin sets created_at/updated_at; update bumps updated_at`.
- `Unit: money helper to_cents(Decimal("12.34")) == 1234; from_cents(1234) == Decimal("12.34")`.

#### 1.3 — Firm, Office, Staff, PracticeArea models + tenancy

**What:** Implement the Firm & Staff cluster (4 tables from data-model-suggestion-1) and the tenant-scoping dependency.

**Design:**
- Models `firms`, `offices`, `staff`, `practice_areas` exactly as in data-model-suggestion-1 (UUID PKs, `staff.role` CHECK enum, `practice_areas.utbms_code_set` CHECK).
- `staff` carries `can_sign_trust_checks` (used by trust phase) and `bar_number`/`bar_state`.
- Tenancy: `auth/deps.py:current_firm_id()` extracts `firm_id` from the JWT claims; a `require_firm_scope` dependency injects it into all queries. In `multi_tenant=False` self-hosted mode, a single firm is auto-provisioned and assumed.
- RBAC matrix (`auth/rbac.py`): map `role` → permission set. Example: only `partner`, `bookkeeper`, `admin` may write trust ledger entries; only `can_sign_trust_checks=True` staff may approve disbursements.

**Testing:**
- `Integration: create firm + staff with role='associate' → persisted; duplicate (firm_id,email) → IntegrityError`.
- `Integration: staff.role='wizard' → CHECK constraint violation`.
- `Unit: rbac.can(staff_role='paralegal', action='trust.write') → False; 'bookkeeper' → True`.
- `Integration: query matters with firm A token never returns firm B rows (tenant isolation)`.

#### 1.4 — Authentication, MFA, JWT sessions, OIDC SSO

**What:** Email/password + TOTP MFA login issuing JWTs; OIDC SSO scaffold for Entra/Google.

**Design:**
- `POST /v1/auth/register-firm` → creates firm + first `admin` staff (bootstrap only).
- `POST /v1/auth/login` → `{email, password}` → if MFA enabled returns `{mfa_required: true, mfa_token}`; else issues access+refresh JWT.
- `POST /v1/auth/mfa/verify` → `{mfa_token, totp_code}` → JWT pair. TOTP via `pyotp`, secret stored encrypted.
- JWT claims: `sub` (staff id), `firm_id`, `role`, `exp`, `iat`. Access TTL 15 min, refresh 14 days. `POST /v1/auth/refresh`.
- Passwords hashed with Argon2 (`argon2-cffi`).
- OIDC: `auth/oidc.py` with Authlib; `GET /v1/auth/oidc/{provider}/start` and `/callback`; provider config per firm in `integrations`.

**Testing:**
- `Integration: register-firm then login (no MFA) → 200 with access+refresh tokens`.
- `Integration: login wrong password → 401 RFC9457 problem (type "invalid-credentials")`.
- `Integration: MFA-enabled login → mfa_required; correct TOTP → tokens; wrong TOTP → 401`.
- `Unit: expired access token → 401; valid refresh → new access token`.
- `Integration (mocked OIDC): callback with valid id_token maps to existing staff by email → tokens`.

#### 1.5 — RFC 9457 errors, pagination, audit log

**What:** Global error contract, web-linking pagination, and the append-only `audit_log`.

**Design:**
- `core/errors.py`: exception handler emitting `application/problem+json` with `type`, `title`, `status`, `detail`, `instance` (RFC 9457). Domain exceptions (`NotFoundError`, `ConflictError`, `TrustComplianceError`, `ValidationError`) map to problem types.
- `core/pagination.py`: cursor pagination; responses include RFC 8288 `Link` header (`rel="next"`/`"prev"`) and `{data, next_cursor}`.
- `audit_log` table (range-partitioned by `ce_time`, monthly partitions auto-created by a Beat job) with CloudEvents attributes (`ce_source`, `ce_type`, `ce_specversion`, `ce_time`) plus `actor_type`, `actor_id`, `actor_ip`, `resource_type`, `resource_id`, `action`, `detail JSONB`.
- `core/audit.py:record(event)` called from a FastAPI middleware/dependency on every mutating request; **append-only** (no UPDATE/DELETE grants on the table).

**Testing:**
- `Integration: GET /v1/matters/{unknown} → 404 problem+json with type and instance set`.
- `Integration: list endpoint with 50 rows, limit=20 → 20 items + Link header rel=next; following cursor returns next page`.
- `Integration: create matter → audit_log row with ce_type="matter.created", actor_id=staff, resource_id=matter`.
- `Integration: attempt UPDATE on audit_log via service → permission/constraint error (append-only enforced)`.

---

## Phase 2: Core Domain — Clients, Matters, Parties, Documents

### Purpose
Build the heart of the data model: clients/contacts, matters with all attributes (fee arrangement, court info, assignments), matter parties, and document management with versioning and S3 storage. This is the centre that every billing, trust, and calendaring feature links to. After this phase, a firm can run intake, open matters, attach parties, and store version-controlled documents.

### Tasks

#### 2.1 — Clients & contacts

**What:** CRUD for `clients` and `client_contacts` with billing preferences.

**Design:**
- Models per data-model-suggestion-1 (`clients.client_type` CHECK, `billing_preferences JSONB`, `portal_enabled`, tags GIN-indexed).
- Endpoints: `POST/GET/PATCH /v1/clients`, `GET /v1/clients/{id}`, nested `/v1/clients/{id}/contacts`.
- `billing_preferences` validated by a Pydantic model: `{requires_ledes: bool, ledes_format: "1998B"|"xml_2_0"|..., requires_utbms: bool, billing_contact_email, payment_terms_days, rate_arrangement}`.

**Testing:**
- `Integration: create client type='corporation' with billing_preferences → persisted & round-trips`.
- `Unit: invalid ledes_format in billing_preferences → ValidationError`.
- `Integration: list clients filtered by tag (GIN) → only tagged clients`.
- `Integration: client of firm A not visible to firm B`.

#### 2.2 — Matters

**What:** Full matter lifecycle CRUD with status state machine.

**Design:**
- `matters` model per suggestion-1 (fee_type, contingency_pct, budget, court fields, three attorney roles, profitability fields, conflict link, `UNIQUE(firm_id, matter_number)`).
- Status state machine: `intake → open → pending/on_hold → closed → archived`. Service validates transitions (e.g., cannot move `archived → open`).
- `matter_number` auto-generated per firm pattern (configurable: `{YYYY}-{seq:04d}`).
- Endpoints: `POST/GET/PATCH /v1/matters`, `GET /v1/matters/{id}` (returns linked counts: parties, deadlines, unbilled time), `POST /v1/matters/{id}/status`.

**Testing:**
- `Integration: create matter → matter_number auto-assigned, status='intake'`.
- `Unit: transition archived→open → InvalidTransitionError`.
- `Integration: duplicate matter_number within firm → 409 ConflictError`.
- `Integration: GET matter returns aggregate counts`.

#### 2.3 — Matter parties

**What:** Manage parties (plaintiff, defendant, opposing counsel, judge, etc.) on a matter.

**Design:**
- `matter_parties` per suggestion-1 with `party_type` CHECK enum, name indexed (supports future conflict search).
- Endpoints: nested `/v1/matters/{id}/parties` CRUD.

**Testing:**
- `Integration: add opposing_counsel party with bar_number → persisted`.
- `Unit: party_type='alien' → CHECK violation`.
- `Integration: search parties by name across firm matters → returns matches (foundation for conflicts)`.

#### 2.4 — Document management with versioning & S3

**What:** Upload, version, and retrieve matter/client documents in S3-compatible storage.

**Design:**
- `documents` model per suggestion-1 (`category` CHECK, `version`, `parent_document_id` self-FK, `is_privileged`, `is_client_visible`, `checksum_sha256`).
- `core/storage.py`: `put(firm_id, key, bytes) -> path`, `presigned_get(path, ttl)`; server-side encryption on; key layout `firms/{firm_id}/matters/{matter_id}/{doc_id}/v{n}/{filename}`.
- Upload flow: client requests presigned upload URL → uploads to S3 → confirms; API records row, computes SHA-256, sets `version`. New version of an existing doc links via `parent_document_id` and increments `version`.
- Endpoints: `POST /v1/documents/upload-url`, `POST /v1/documents` (confirm), `GET /v1/documents/{id}` (presigned download), `GET /v1/matters/{id}/documents`.

**Testing:**
- `Integration (MinIO via Testcontainers): upload→confirm → row created, checksum matches, presigned download retrieves bytes`.
- `Integration: upload new version → version=2, parent_document_id set, both retrievable`.
- `Integration: privileged doc not returned in client-portal-scoped query`.
- `Unit: presigned URL expires per ttl`.

---

## Phase 3: Time, Expenses & UTBMS — The Billing Engine Inputs

### Purpose
Capture the billable inputs: UTBMS reference codes, manual time entries (with timers), and expenses, all validated against the correct code set. This is where the product starts earning its keep, and it feeds Phase 4 (invoicing) and Phase 5 (trust). After this phase, attorneys can log time and expenses against matters with UTBMS codes ready for LEDES export.

### Tasks

#### 3.1 — UTBMS reference data & seeding

**What:** Load the UTBMS code sets (Litigation, IP, Counseling, Project, Bankruptcy) into `utbms_codes`.

**Design:**
- `utbms_codes` per suggestion-1 (`code_set`, `code_type` task/activity/expense, `code`, `description`, `UNIQUE(code_set,code_type,code)`).
- `reference/utbms/*.json` seed files; `make seed` idempotently upserts. Source: UTBMS published code sets (utbms.com).
- Endpoint: `GET /v1/utbms/codes?code_set=litigation&code_type=task` (read-only).

**Testing:**
- `Integration: make seed → expected counts per code set; re-run → no duplicates`.
- `Integration: GET filtered codes → only matching set/type`.
- `Unit: duplicate (set,type,code) insert → IntegrityError`.

#### 3.2 — Time entries with timers

**What:** Manual time entry, one-click timer start/stop, UTBMS code assignment.

**Design:**
- `time_entries` per suggestion-1: `duration_hours NUMERIC(5,2)` (industry convention; 0.10 = 6 min), `is_billable`, `rate_cents`, `amount_cents`, `utbms_task_code_id`/`utbms_activity_code_id` FKs, `status` enum (`draft|ai_captured|reviewed|approved|invoiced|written_off`), `source` enum (`manual|timer|ai_passive|calendar_import`), AI fields nullable for now.
- Rate resolution order: explicit entry rate → matter rate → staff rate → firm default; `amount_cents = round(duration_hours * rate_cents)`.
- UTBMS validation service: assigned `utbms_task_code_id` must belong to the matter's practice-area `utbms_code_set`.
- Timer: `POST /v1/timers/start {matter_id}` (Redis-backed), `POST /v1/timers/{id}/stop` → creates a `draft` time entry with computed duration.
- Endpoints: `POST/GET/PATCH /v1/time-entries`, `POST /v1/time-entries/{id}/approve`.

**Testing:**
- `Unit: amount_cents = round(2.50h * 30000c) = 75000`.
- `Unit: rate resolution falls back matter→staff→firm`.
- `Integration: assign litigation task code to IP-practice matter → 422 Trust/billing validation error`.
- `Integration: timer start then stop after mocked clock advance → entry with correct duration_hours`.
- `Integration: approve entry → status='approved'; audit_log records it`.

#### 3.3 — Expenses

**What:** Expense entry with UTBMS expense codes and optional receipt document.

**Design:**
- `expenses` per suggestion-1 (`category` CHECK, `utbms_expense_code_id` FK, `receipt_document_id` FK, `status` enum).
- Endpoints: `POST/GET/PATCH /v1/expenses`, nested under matter.

**Testing:**
- `Integration: create billable expense category='filing_fee' with expense code → persisted`.
- `Integration: link receipt document → retrievable; non-expense UTBMS code rejected`.

---

## Phase 4: Invoicing & LEDES Export

### Purpose
Turn approved time and expenses into invoices, collect payments, and export machine-readable LEDES bills for corporate clients. This realises the "batch invoice generation + LEDES/UTBMS export" MVP requirement and is the firm's revenue path. After this phase, a firm can batch-bill matters, send invoices, record payments, and produce LEDES 1998B / XML 2.0 files.

### Tasks

#### 4.1 — Invoice generation (batch billing)

**What:** Generate invoices from approved, uninvoiced time/expenses across one or many matters.

**Design:**
- `invoices` + `invoice_line_items` + `payments` per suggestion-1. Invoice `status` enum (`draft|ai_drafted|pending_review|sent|viewed|partially_paid|paid|overdue|written_off|void`).
- Batch service `billing.generate(firm_id, matter_ids, period)`:
  1. Select `approved` time entries + `approved` expenses with `invoice_id IS NULL`.
  2. Create invoice per matter (or consolidated per client per `billing_preferences`).
  3. Create `invoice_line_items` carrying `utbms_task_code`, `utbms_activity_code`, `utbms_expense_code`, `timekeeper_id`, `timekeeper_classification`.
  4. Mark source entries `status='invoiced'`, set their `invoice_id`.
  5. Compute `subtotal/tax/total/balance_due` in cents; `currency` from client/firm (ISO 4217).
- Endpoints: `POST /v1/invoices/generate`, `GET /v1/invoices`, `GET /v1/invoices/{id}`, `POST /v1/invoices/{id}/finalize` (draft→pending_review→sent), `POST /v1/invoices/{id}/void`.

**Testing:**
- `Integration: 3 approved time entries on a matter → 1 invoice with 3 line items, entries marked invoiced`.
- `Integration: re-run generate → no double-billing (already-invoiced entries excluded)`.
- `Unit: total_cents = sum(line amounts) + tax; balance_due = total - amount_paid`.
- `Integration: void invoice → line entries revert to 'approved' (re-billable)`.

#### 4.2 — LEDES export (1998B + XML 2.0)

**What:** Serialise an invoice to LEDES 1998B (pipe-delimited) and LEDES XML 2.0, tracked in `ledes_exports`.

**Design:**
- `services/ledes.py` with `to_1998b(invoice) -> str` and `to_xml_2_0(invoice) -> bytes`.
- **1998B** is pipe-delimited with a fixed header line `LEDES1998B[]` and field order per LOC spec: `INVOICE_DATE|INVOICE_NUMBER|CLIENT_ID|LAW_FIRM_MATTER_ID|INVOICE_TOTAL|BILLING_START_DATE|BILLING_END_DATE|INVOICE_DESCRIPTION|LINE_ITEM_NUMBER|EXP/FEE/INV_ADJ_TYPE|LINE_ITEM_NUMBER_OF_UNITS|LINE_ITEM_ADJUSTMENT_AMOUNT|LINE_ITEM_TOTAL|LINE_ITEM_DATE|LINE_ITEM_TASK_CODE|LINE_ITEM_EXPENSE_CODE|LINE_ITEM_ACTIVITY_CODE|TIMEKEEPER_ID|LINE_ITEM_DESCRIPTION|LAW_FIRM_ID|LINE_ITEM_UNIT_COST|TIMEKEEPER_NAME|TIMEKEEPER_CLASSIFICATION|CLIENT_MATTER_ID[]` then one line per line item; dates `YYYYMMDD`; amounts as decimal dollars.
- **XML 2.0** generated per the LEDES XML 2.0 schema (ledes.org), validated against bundled XSD.
- `ledes_exports` row records `format`, `file_path` (S3), `exported_by_id`, `submission_status`.
- Endpoint: `POST /v1/invoices/{id}/ledes?format=1998B|xml_2_0` → returns file + records export.

**Testing:**
- `Fixture: known invoice → 1998B output byte-equal to committed golden file`.
- `Integration: XML 2.0 output validates against bundled LEDES XSD`.
- `Unit: missing UTBMS task code on a fee line → LedesValidationError naming the line`.
- `Integration: export records ledes_exports row with format and S3 path`.

#### 4.3 — Payments & online collection (LawPay/Stripe)

**What:** Record payments against invoices, including operating and trust-sourced, plus online card/ACH via LawPay/Stripe.

**Design:**
- `payments` per suggestion-1 (`payment_method` CHECK incl. `lawpay`, `trust_disbursement`; `trust_ledger_entry_id` FK; `lawpay_transaction_id`, `stripe_payment_id`).
- `integrations/lawpay.py` + `stripe.py`: create charge against the **operating** merchant account; webhook updates payment status. (Trust-sourced payments handled in Phase 5.)
- On payment: update invoice `amount_paid_cents`, `balance_due_cents`, status (`partially_paid`/`paid`).
- Endpoints: `POST /v1/invoices/{id}/payments`, `POST /v1/webhooks/lawpay`, `POST /v1/webhooks/stripe`.

**Testing:**
- `Integration: record $500 payment on $1000 invoice → partially_paid, balance 500`.
- `Integration (mocked LawPay): valid webhook signature → payment recorded, 200; invalid signature → 401, no record`.
- `Unit: payment exceeding balance_due → 422`.

---

## Phase 5: Trust Accounting (IOLTA) with Continuous Three-Way Reconciliation

### Purpose
Implement the compliance core that no incumbent does in real time: IOLTA trust accounts, per-client/per-matter ledgers with running balances, and **continuous** three-way reconciliation that flags discrepancies the moment they occur (ABA Model Rule 1.15). This is a headline differentiator. After this phase, the platform enforces fund separation at the DB level, prevents overdrafts of client trust balances, and produces three-way reconciliation reports.

### Tasks

#### 5.1 — Trust accounts & ledger entries

**What:** Model IOLTA accounts and the per-client/matter transaction ledger with running balances.

**Design:**
- `trust_accounts` + `trust_ledger_entries` per suggestion-1. `trust_ledger_entries.amount_cents` positive (deposit) / negative (disbursement); `running_balance_cents` maintained per (account, client, matter) chain; `entry_type` CHECK enum; `entered_by_id`, `approved_by_id`.
- **Invariants enforced in `services/trust_ledger.py` inside a serializable transaction:**
  1. No ledger entry without a valid trust account + client.
  2. A disbursement cannot drive a client's matter trust balance below zero (no using one client's funds for another — Rule 1.15 commingling prevention).
  3. Disbursements require `approved_by_id` whose staff `can_sign_trust_checks=True`.
  4. `running_balance_cents` recomputed atomically; concurrent writes serialized via `SELECT ... FOR UPDATE` on the account+client balance row.
- Endpoints: `POST /v1/trust/accounts`, `POST /v1/trust/entries` (deposit), `POST /v1/trust/disbursements` (requires approval), `GET /v1/trust/ledger?client_id&matter_id`, `GET /v1/trust/balances`.

**Testing:**
- `Integration: deposit $5000 then disburse $2000 for same client → running balances 5000, 3000`.
- `Integration: disburse $6000 against $5000 balance → TrustComplianceError, no row written`.
- `Integration: disbursement approved by staff without can_sign_trust_checks → 403`.
- `Integration (concurrency): two simultaneous disbursements that together overdraw → exactly one succeeds (serializable)`.
- `Integration: client A funds cannot pay client B disbursement → blocked`.

#### 5.2 — Trust-to-invoice payment linkage

**What:** Pay an invoice from a client's trust balance, creating a linked disbursement.

**Design:**
- `billing.pay_from_trust(invoice_id, amount)`:
  1. Verify client trust balance ≥ amount (per 5.1 invariant).
  2. Create `trust_ledger_entries` disbursement (`entry_type='fee_payment'`, `invoice_id` set).
  3. Create `payments` row (`payment_method='trust_disbursement'`, `trust_ledger_entry_id` set).
  4. Update invoice paid/balance.
  All in one transaction — three-way link (invoice ↔ payment ↔ trust entry) preserved.
- Endpoint: `POST /v1/invoices/{id}/pay-from-trust`.

**Testing:**
- `Integration: pay $1000 invoice from $3000 trust → trust ledger -1000, payment row linked, invoice paid`.
- `Integration: pay-from-trust exceeding trust balance → TrustComplianceError, nothing written`.
- `Integration: resulting records satisfy three-way link (invoice→payment→trust_entry)`.

#### 5.3 — Continuous three-way reconciliation

**What:** Compute and persist three-way reconciliation (bank vs. book vs. sum-of-client-ledgers) continuously and on demand.

**Design:**
- `services/reconciliation.py:reconcile(trust_account_id, as_of)` computes:
  - `book_balance` = sum of all ledger entries.
  - `client_ledger_total` = sum of per-client running balances.
  - `bank_statement_balance` = from `trust_accounts.bank_balance_cents` (manual or bank-feed Phase 8).
  - `bank_to_book_difference`, `book_to_client_difference`, `uncleared_deposits/disbursements`, `is_balanced` (all diffs zero).
  - Writes a `trust_reconciliations` snapshot.
- **Continuous trigger:** every trust ledger write enqueues a Celery task that re-runs `reconcile`; if `is_balanced=False`, emits an alert (audit event `trust.reconciliation.discrepancy` + notification) — this is the real-time differentiator vs. periodic incumbents.
- Beat job: nightly reconciliation sweep across all accounts.
- Endpoints: `POST /v1/trust/accounts/{id}/reconcile`, `GET /v1/trust/accounts/{id}/reconciliations`.

**Testing:**
- `Unit: balanced account → is_balanced=True, all diffs 0`.
- `Unit: book ≠ sum(client ledgers) → book_to_client_difference set, is_balanced=False`.
- `Integration: ledger write triggers async reconcile → snapshot row created`.
- `Integration: induced discrepancy → audit event trust.reconciliation.discrepancy + alert dispatched`.
- `Integration: uncleared deposit excluded from bank-cleared balance correctly`.

---

## Phase 6: Calendar, Court Deadlines & Reminders

### Purpose
Provide court-aware calendaring: jurisdiction deadline rules, matter deadlines (manual + rule-derived), and multi-channel reminders. Satisfies the MVP "calendar and court deadline tracking with reminders" requirement and lays groundwork for Phase 9's AI court-doc extraction. After this phase, entering a trigger event auto-populates deadlines and attorneys receive reminders.

### Tasks

#### 6.1 — Court rules & deadline derivation

**What:** Store jurisdiction deadline rules and derive matter deadlines from trigger events.

**Design:**
- `court_rules` per suggestion-1 (`jurisdiction`, `trigger_event`, `days_offset`, `calendar_type` calendar/business/court days, `deadline_type`).
- `services/deadlines.py:apply_rules(matter, trigger_event, event_date)` → for each matching rule, compute due date honouring `calendar_type` (skip weekends/court holidays for business/court days) and create `matter_deadlines`.
- Seed common federal rules (e.g., FRCP answer = 21 calendar days after service) in `reference/court_rules/`.
- Endpoint: `POST /v1/matters/{id}/deadlines/derive {trigger_event, event_date}`.

**Testing:**
- `Unit: FRCP answer rule, complaint served 2026-06-01 → due 2026-06-22 (21 calendar days)`.
- `Unit: business-days rule lands on Saturday → rolls to next business day`.
- `Integration: derive on matter creates expected matter_deadlines with ai_extracted=False`.

#### 6.2 — Matter deadlines & calendar

**What:** CRUD for deadlines with status, priority, assignment, and a calendar feed.

**Design:**
- `matter_deadlines` per suggestion-1 (`deadline_type` CHECK, `status` enum incl. `at_risk`, `reminder_days_before INT[] DEFAULT {7,3,1}`, `assigned_to_id`).
- `GET /v1/calendar?from&to&staff_id` returns combined deadlines + tasks; iCal feed `GET /v1/calendar/{staff_id}.ics`.
- Conflict-of-interest hooks deferred to Phase 9.

**Testing:**
- `Integration: create deadline → appears in calendar range; outside range excluded`.
- `Integration: iCal feed validates as RFC 5545`.
- `Unit: deadline within 24h with status upcoming → flagged at_risk by sweep`.

#### 6.3 — Reminder dispatch

**What:** Scheduled reminders via email (and portal notification) per `reminder_days_before`.

**Design:**
- Beat job daily computes due reminders; Celery task sends email (SMTP/SES) and creates portal notification rows; idempotent (dedupe by deadline+offset+date).
- Notification channels abstracted in `services/notifications.py`.

**Testing:**
- `Integration: deadline due in 3 days with offsets {7,3,1} → exactly one reminder dispatched on the 3-day mark`.
- `Integration: re-run sweep same day → no duplicate reminder (idempotent)`.

---

## Phase 7: Client Portal & Public REST API + OpenAPI

### Purpose
Expose the two external-facing surfaces: a secure client portal (messaging, document sharing, invoice viewing/payment) and the documented public REST API with OpenAPI 3.1 for integrations. Completes the MVP feature set. After this phase, clients can log into a portal, and third parties can integrate against a published, versioned API.

### Tasks

#### 7.1 — Client portal backend (scoped auth + messaging)

**What:** Portal authentication for `client_contacts` and bi-directional messaging.

**Design:**
- Portal users authenticate as `client_contacts` (`is_portal_user=True`); JWT carries `portal=true`, `client_id`, scoped to matters where the client is the client.
- `messages` table (new, additive): `{id, matter_id, sender_type(staff|client), sender_id, body, created_at, read_at}`.
- Portal sees only `documents` with `is_client_visible=True` and never `is_privileged` unless explicitly shared.
- Endpoints (portal-scoped): `GET /portal/matters`, `GET /portal/matters/{id}/messages`, `POST /portal/matters/{id}/messages`, `GET /portal/documents/{id}` (download if visible), `GET /portal/invoices`, `POST /portal/invoices/{id}/pay`.

**Testing:**
- `Integration: portal token cannot access /v1/* staff endpoints → 403`.
- `Integration: portal user sees only their client's matters and visible documents`.
- `Integration: client sends message → staff sees it on matter; privileged doc never exposed`.

#### 7.2 — Public REST API hardening & OpenAPI 3.1

**What:** Finalise the developer-facing API: versioning, rate limiting, API keys/OAuth scopes, and published OpenAPI 3.1 spec.

**Design:**
- All resource routers under `/v1`; OpenAPI auto-generated by FastAPI, exported to `docs/openapi.json` in CI.
- Developer auth: OAuth 2.0 client-credentials flow for server-to-server integrations; scopes per resource (`matters:read`, `billing:write`, `trust:read`...).
- Rate limiting via Redis (token bucket) keyed by client/firm; 429 with RFC 9457 body + `Retry-After`.
- Webhooks out: firms register endpoints; events (`matter.created`, `invoice.paid`, `deadline.upcoming`, `trust.reconciliation.discrepancy`) delivered with HMAC signature + retry.

**Testing:**
- `Integration: generated openapi.json validates against OpenAPI 3.1 meta-schema`.
- `Integration: client-credentials token with scope matters:read can GET matters, cannot POST → 403`.
- `Integration: exceed rate limit → 429 with Retry-After`.
- `Integration (mocked receiver): invoice.paid fires signed webhook; bad HMAC rejected by receiver fixture; failed delivery retried`.

#### 7.3 — Next.js frontend (dashboard + portal)

**What:** Build the staff dashboard and client portal web apps against the typed API client.

**Design:**
- Typed client generated from `openapi.json`. Dashboard-first landing surfacing overdue tasks, unbilled time, upcoming deadlines, trust alerts (per Clio UX research).
- Routes: `(dashboard)`: matters list/detail, time entry + timer widget, billing/invoices, trust ledger + reconciliation status, calendar. `(portal)`: messages, documents, invoices + pay.
- Auth via JWT in httpOnly cookies; MFA flow; TanStack Query for server state with optimistic time-entry creation.

**Testing:**
- `E2E (Playwright): login→MFA→dashboard shows unbilled time widget`.
- `E2E: create matter, log time via timer, generate invoice → invoice appears`.
- `E2E (portal): client logs in, views invoice, pays via mocked LawPay → status paid`.
- `Component: trust reconciliation banner renders "discrepancy" state when is_balanced=false`.

---

## Phase 8: External Integrations — Accounting, M365/Google, Payments-Trust, PACER

### Purpose
Connect the platform to the systems firms already use, via the `integrations` OAuth model. Delivers v1.1 "QuickBooks Online and Xero integration" plus bank feeds for trust reconciliation, email/calendar sync (foundation for passive capture), and PACER court data. After this phase, accounting syncs, bank feeds power real reconciliation, and federal docket data flows in.

### Tasks

#### 8.1 — Integration framework & OAuth token store

**What:** Generic OAuth-connection management for all providers.

**Design:**
- `integrations` per suggestion-1 (`provider` CHECK, encrypted `oauth_access_token`/`refresh_token`, `token_expires_at`, `scopes`, `last_sync_at`, `sync_error`, `UNIQUE(firm_id, provider)`).
- Tokens encrypted at rest (Fernet/KMS). Beat job refreshes tokens before expiry.
- Endpoints: `GET /v1/integrations`, `POST /v1/integrations/{provider}/connect` (OAuth start), `/callback`, `DELETE /v1/integrations/{provider}`.

**Testing:**
- `Integration (mocked OAuth): connect QBO → integration row status='connected', tokens encrypted`.
- `Unit: token within refresh window → refresh task obtains new token; refresh failure → status='error'`.

#### 8.2 — QuickBooks Online & Xero sync

**What:** One-way sync of invoices/payments to QBO/Xero for firms preferring external accounting.

**Design:**
- `integrations/quickbooks.py`, `xero.py`: map invoice + line items → external invoice; payment → external payment. Idempotent via stored external IDs. Trust transactions explicitly **excluded** from operating-ledger sync (compliance).
- Celery task on invoice `sent`/`paid` events.

**Testing:**
- `Integration (mocked QBO API): invoice sent → external invoice created, external_id stored`.
- `Integration: re-sync same invoice → no duplicate (idempotent)`.
- `Unit: trust_disbursement payment is not synced to operating ledger`.

#### 8.3 — Bank feeds for trust reconciliation

**What:** Import bank transactions to populate `trust_accounts.bank_balance_cents` and match against ledger entries.

**Design:**
- Bank-feed provider (Plaid-style abstraction) imports cleared transactions; matching service marks `trust_ledger_entries.cleared=True` and updates `bank_balance_cents`; feeds Phase 5 reconciliation with real bank data.

**Testing:**
- `Integration (mocked feed): import matching deposit → ledger entry cleared, bank balance updated`.
- `Integration: unmatched bank transaction → surfaced as reconciliation exception`.

#### 8.4 — Microsoft 365 / Google Workspace (email & calendar) + PACER

**What:** Connect mailbox/calendar (foundation for passive capture) and PACER docket retrieval.

**Design:**
- M365 (Graph) / Google APIs: read calendar events and email metadata (subject/recipients/timestamps) into a normalized `activity_events` staging table (new, additive) for Phase 9 passive capture; OIDC SSO reuse.
- `integrations/pacer.py`: token-based (not OAuth) auth per standards.md; PACER Case Locator + docket retrieval populating `matters.pacer_case_id` and feeding deadline derivation.

**Testing:**
- `Integration (mocked Graph): calendar sync → activity_events rows created with matter hint`.
- `Integration (mocked PACER): case lookup by number → docket entries returned, deadlines derivable`.

---

## Phase 9: AI-Native Capabilities

### Purpose
Deliver the differentiators that make the platform AI-native: passive time capture, court-document deadline extraction, AI invoice narratives, matter profitability forecasting, and conflict-of-interest NLP. These build on the data accumulated in Phases 2–8. After this phase, the platform proactively captures billable time, extracts deadlines from filings, drafts narratives, forecasts profitability, and screens conflicts.

### Tasks

#### 9.1 — LLM client abstraction

**What:** Provider-agnostic LLM interface supporting Anthropic/OpenAI/local with structured output.

**Design:**
- `ai/llm_client.py`: `complete(system, messages, response_model: type[BaseModel]) -> BaseModel` with JSON-schema-constrained output, retries, token accounting. Provider chosen via `Settings.llm_provider`; self-hosted firms can point at a local model for privilege.

**Testing:**
- `Unit (mocked provider): structured call returns validated Pydantic model; malformed JSON → retry then error`.
- `Unit: provider switch via settings selects correct adapter`.

#### 9.2 — Passive AI time capture

**What:** Generate draft time entries from `activity_events` (email, doc edits, calendar) without attorney input.

**Design:**
- Celery task scans new `activity_events`, clusters by matter (matter hint from recipients/subject/doc path), and for each cluster prompts the LLM to draft a time entry: estimated `duration_hours`, UTBMS task/activity codes, and `ai_narrative`.
- Writes `time_entries` with `source='ai_passive'`, `status='ai_captured'`, `ai_source_type`, `ai_source_id`, `ai_confidence`. **Always requires human review** before billing (`ai_captured → reviewed → approved`).
- Prompt template (system): *"You are a legal billing assistant. Given the following attorney activity, draft a single billable time entry. Output strictly matching the schema. Use UTBMS codes from the provided list for practice area {area}. Do not fabricate work not evidenced by the activity."* User content: serialized activity cluster + candidate UTBMS codes.

**Testing:**
- `Unit (mocked LLM): activity cluster → draft entry with source=ai_passive, status=ai_captured, confidence set`.
- `Integration: ai_captured entry excluded from invoicing until approved`.
- `Unit: low-confidence (<0.5) entries flagged for mandatory review`.

#### 9.3 — AI court-document parser

**What:** Extract deadlines, hearing dates, and parties from uploaded court filings.

**Design:**
- On upload of `category` pleading/motion/court_order, a task runs `pdfplumber`/`python-docx` (OCR fallback) → text → LLM extraction into structured `{deadlines: [{type, date, description}], parties: [{name, role}]}`.
- Creates `matter_deadlines` with `ai_extracted=True`, `source_document_id` set, status `upcoming`; creates `matter_parties` suggestions for review.
- Prompt instructs extraction of explicit dates only; ambiguous dates flagged, not guessed.

**Testing:**
- `Fixture (mocked LLM, real PDF): sample scheduling order → expected deadlines created with ai_extracted=True, source_document_id linked`.
- `Integration: scanned-image PDF triggers OCR path then extraction`.
- `Unit: no dates found → no deadlines created, no error`.

#### 9.4 — AI invoice narratives & profitability forecasting

**What:** Draft invoice narratives from raw time entries; forecast matter profitability at intake.

**Design:**
- Narratives: `ai/narratives.py` rewrites terse time-entry descriptions into client-ready, UTBMS-consistent narratives; sets `invoices.ai_narrative_generated=True`; attorney edits before send.
- Profitability: `ai/profitability.py` computes `matters.ai_profitability_score` at intake from historical realisation rates, write-offs, and matter complexity for similar past matters (practice area, fee type, client type); returns predicted realisation % + risk factors.

**Testing:**
- `Unit (mocked LLM): terse entries → polished narratives preserving UTBMS codes and hours`.
- `Unit: profitability score computed from seeded historical matters → deterministic given fixed features`.
- `Integration: new matter at intake → ai_profitability_score populated`.

#### 9.5 — Conflict-of-interest NLP checker

**What:** Screen a prospective client/matter against existing parties/clients using name-matching + NLP.

**Design:**
- `conflict_checks` per suggestion-1 (`parties_checked TEXT[]` GIN-indexed, `result` enum, `conflicts_found JSONB`).
- `services/conflicts.py`: fuzzy/embedding match of prospective parties against `matter_parties`, `clients`, `matter_parties.organisation`; LLM adjudicates relationship type (current client, adverse party, etc.) into `conflicts_found`.
- Endpoint: `POST /v1/conflict-checks {prospective_client_name, parties[]}` → result + matches. Matter cannot move `intake→open` until `conflict_cleared=True`.

**Testing:**
- `Integration: prospective party matches an opposing_counsel in another matter → result='conflict_found' with detail`.
- `Unit: fuzzy match "Acme Corp" vs "ACME Corporation" → candidate match`.
- `Integration: matter open transition blocked while conflict_cleared=False`.

---

## Phase 10: MCP Server, Compliance Hardening & Deployment

### Purpose
Ship the AI-assistant integration surface (MCP — a greenfield differentiator), finalise the SOC 2 / ISO 27001 control affordances, and harden deployment for both SaaS and self-hosted. After this phase, AI assistants can safely operate on firm data via natural language, and the platform is production-deployable with documented security controls.

### Tasks

#### 10.1 — MCP server

**What:** Expose matter/billing/contact/trust tools to AI assistants via Model Context Protocol.

**Design:**
- `mcp/mcp_server.py` using the `mcp` SDK; tools: `list_matters`, `get_matter`, `create_time_entry`, `get_trust_balance`, `list_deadlines`, `search_contacts`. Each tool authenticates via a scoped firm token and is subject to the same RBAC + audit logging as the REST API. Write tools (e.g., `create_time_entry`) produce `draft`/`ai_captured` records requiring human approval.

**Testing:**
- `Integration: MCP get_trust_balance returns same number as REST endpoint for the firm`.
- `Integration: MCP create_time_entry → status='ai_captured', audit_log records actor_type='ai'`.
- `Integration: tool call with insufficient scope → denied`.

#### 10.2 — Compliance & security hardening

**What:** Encryption, audit completeness, data-subject rights, retention — mapping to SOC 2 / ISO 27001 / 27701 / GDPR/CCPA.

**Design:**
- Encryption at rest (DB + S3 SSE) and in transit (TLS); secrets via env/KMS; MFA enforced for staff with trust permissions.
- Audit-log coverage check: every mutating endpoint emits an audit event (test-enforced).
- GDPR/CCPA: `POST /v1/data-subject/export` and `/delete` (with legal-hold override so privileged matter data isn't deleted while retention applies); retention policies per firm.
- NIST CSF mapping documented in `docs/architecture.md`.

**Testing:**
- `Integration: every router with a POST/PATCH/DELETE emits an audit_log row (parametrized coverage test)`.
- `Integration: data-subject export returns the contact's data; delete respects legal hold`.
- `Integration: staff with trust permission but no MFA enrolled → blocked from trust writes`.

#### 10.3 — Deployment (SaaS + self-hosted)

**What:** Production Docker images, compose/Helm, migrations-on-deploy, backups, and self-hosted single-tenant mode.

**Design:**
- `docker-compose.prod.yml` (Postgres, Redis, MinIO, api, worker, beat, web behind reverse proxy/TLS). Optional Helm chart for k8s SaaS.
- `multi_tenant=False` self-hosted mode auto-provisions one firm and skips firm-registration; same image.
- Migrations run on startup via entrypoint; nightly pg_dump + S3 backup (ISO 22301 continuity); health/readiness probes.

**Testing:**
- `E2E (CI): docker-compose.prod up → migrate → register firm → create matter → generate invoice → green`.
- `Integration: self-hosted mode (multi_tenant=False) auto-provisions firm; registration endpoint disabled`.
- `Integration: backup job produces restorable dump (restore into fresh DB, row counts match)`.

---

## Phase Summary & Dependencies

```
Phase 1: Foundation (auth, tenancy, DB core, audit, errors)   ── required by everything
    │
Phase 2: Core Domain (clients, matters, parties, documents)   ── requires 1
    │
Phase 3: Time, Expenses & UTBMS                               ── requires 2
    │
    ├── Phase 4: Invoicing & LEDES Export                     ── requires 3
    │       │
    │       └── Phase 5: Trust Accounting & 3-way Recon       ── requires 4 (invoice↔trust link)
    │
    └── Phase 6: Calendar, Deadlines & Reminders              ── requires 2 (parallel with 4/5)
            │
Phase 7: Client Portal & Public API + OpenAPI + Frontend      ── requires 4, 5, 6
    │
Phase 8: External Integrations (QBO/Xero, M365/Google,        ── requires 5 (bank feed),
         bank feeds, PACER)                                       7 (OAuth UI); 8.4 enables 9.2/9.3
    │
Phase 9: AI Capabilities (passive capture, court parser,      ── requires 3,4,6,8.4;
         narratives, profitability, conflicts)                    9.5 (conflicts) requires 2
    │
Phase 10: MCP Server, Compliance Hardening, Deployment        ── requires all prior
```

**Parallelism opportunities:**
- **Phase 6** (calendar/deadlines) can be built concurrently with **Phases 4 and 5**, since it only depends on Phase 2.
- Within Phase 8, **8.2 (accounting)**, **8.3 (bank feeds)**, and **8.4 (M365/Google/PACER)** can be developed in parallel once **8.1** (integration framework) exists.
- The **Next.js frontend (7.3)** can begin against the OpenAPI spec as soon as each backend domain's endpoints stabilise, in parallel with backend phases.
- Within Phase 9, the five AI tasks are independent of one another once **9.1 (LLM client)** exists.

---

## Definition of Done (per phase)

A phase is complete only when all of the following hold:

1. All tasks in the phase are implemented.
2. All unit and mocked-integration tests pass; real-DB integration tests pass under Testcontainers Postgres.
3. `ruff check` and `ruff format --check` pass (lint + format clean).
4. `mypy --strict` passes; `bandit` reports no high-severity findings.
5. `docker compose build` succeeds for all affected services.
6. The phase's headline capability works end-to-end (demonstrated by at least one e2e/Playwright test where a user surface exists).
7. New configuration options are documented in `.env.example` and `docs/architecture.md`.
8. New API endpoints appear in the generated `docs/openapi.json` and validate against the OpenAPI 3.1 meta-schema.
9. Alembic migration(s) are created, reversible (`upgrade`/`downgrade` tested), and reviewed.
10. Every new mutating endpoint emits an `audit_log` event (verified by the audit-coverage test).
11. Money is handled exclusively in integer cents; no floating-point in trust/billing paths.
12. For trust-related work: ABA Model Rule 1.15 invariants (fund separation, no overdraft, approval gating) are enforced and covered by tests.
```