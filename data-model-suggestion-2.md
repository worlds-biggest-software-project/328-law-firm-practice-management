# Data Model Suggestion 2: Hybrid Relational + JSONB

> Project: Law Firm Practice Management · Created: 2025-05-25

## Philosophy

This model keeps core operational entities relational — firms, staff, clients, matters, trust accounts — while collapsing variable-structure data into JSONB columns. Matter parties, workflow tasks, court deadlines, and engagement details live as JSONB arrays on the matter. Invoices embed line items and LEDES metadata. Trust ledger entries remain relational because trust accounting requires transactional integrity and three-way reconciliation queries that are impractical in JSONB.

The hybrid approach reduces the schema from 27 tables to 9 while preserving the compliance-critical separation between trust and operating funds. Adding a new matter type, party role, or deadline category requires no migration — just a code change. This makes the platform fast to iterate during early development while maintaining the trust accounting rigor that state bars require.

**Best for:** Startups and solo/small firm deployments where rapid iteration matters, the firm doesn't have complex LEDES/UTBMS requirements, and trust accounting is the primary compliance concern.

**Trade-offs:**
- (+) 9 tables — dramatically simpler to maintain and deploy
- (+) Adding new matter types, party roles, or task types requires no migration
- (+) Matter is a self-contained document with all context in one row
- (+) Trust accounting remains fully relational with transactional integrity
- (-) LEDES export requires JSONB traversal to extract line-item-level UTBMS codes
- (-) Conflict-of-interest search across matter parties requires JSONB path queries
- (-) No foreign-key enforcement for parties, tasks, or deadlines within JSONB
- (-) Complex cross-matter reporting requires JSONB aggregation

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| ABA Model Rule 1.15 | `trust_accounts` and `trust_ledger_entries` remain fully relational — trust integrity not compromised by JSONB |
| LEDES 1998B / XML 2.0 | Invoice `line_items` JSONB includes UTBMS task/activity/expense codes for LEDES field mapping |
| UTBMS | UTBMS codes stored as text fields on time entries and invoice line items; reference validation at application layer |
| PACER / CM/ECF | `matters.court_info` JSONB includes PACER case ID; `matters.deadlines` JSONB tracks court dates |
| ISO 4217 | `currency` fields on trust accounts and invoices |
| SOC 2 / ISO 27001 | `audit_log` provides continuous monitoring evidence |
| CloudEvents | `audit_log` follows CloudEvents attribute naming |

---

## Firms & Staff

```sql
CREATE TABLE firms (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name TEXT NOT NULL,
    ein TEXT,
    default_hourly_rate_cents BIGINT,
    default_currency TEXT DEFAULT 'USD',
    iolta_jurisdictions TEXT[] DEFAULT '{}',
    settings JSONB DEFAULT '{}',
    -- settings example:
    -- {
    --   "address": {"street": "...", "city": "...", "state": "...", "zip": "..."},
    --   "offices": [{"name": "Main", "address": {...}, "bar_jurisdiction": "CA"}],
    --   "practice_areas": [
    --     {"code": "LIT", "name": "Litigation", "utbms_code_set": "litigation"},
    --     {"code": "CORP", "name": "Corporate", "utbms_code_set": "counseling"}
    --   ],
    --   "workflow_templates": [
    --     {"id": "uuid", "name": "Litigation Matter Onboarding", "practice_area": "LIT",
    --      "steps": [
    --        {"step": 1, "name": "Conflict check", "assignee_role": "paralegal"},
    --        {"step": 2, "name": "Engagement letter", "assignee_role": "partner", "depends_on": 1},
    --        {"step": 3, "name": "Open matter file", "assignee_role": "legal_assistant", "depends_on": 2}
    --      ]}
    --   ],
    --   "court_rules": [
    --     {"jurisdiction": "CA", "trigger": "complaint_served", "deadline_type": "answer",
    --      "days": 30, "calendar_type": "calendar_days"}
    --   ],
    --   "integrations": {
    --     "quickbooks_online": {"status": "connected", "realm_id": "..."},
    --     "gmail": {"status": "connected"}
    --   }
    -- }
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE staff (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    firm_id UUID NOT NULL REFERENCES firms(id),
    email TEXT NOT NULL,
    full_name TEXT NOT NULL,
    role TEXT NOT NULL CHECK (role IN (
        'partner', 'of_counsel', 'associate', 'paralegal', 'legal_assistant',
        'bookkeeper', 'admin', 'intern'
    )),
    is_active BOOLEAN DEFAULT TRUE,
    hourly_rate_cents BIGINT,
    profile JSONB DEFAULT '{}',
    -- profile example:
    -- {
    --   "title": "Senior Associate",
    --   "bar_number": "SBN-123456", "bar_state": "CA",
    --   "office": "San Francisco",
    --   "target_billable_hours_annual": 1800,
    --   "can_sign_trust_checks": false,
    --   "origination_credit_pct": 100.0,
    --   "phone": "415-555-0100"
    -- }
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (firm_id, email)
);
CREATE INDEX idx_staff_firm ON staff(firm_id);
CREATE INDEX idx_staff_profile ON staff USING GIN (profile);
```

---

## Clients

```sql
CREATE TABLE clients (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    firm_id UUID NOT NULL REFERENCES firms(id),
    client_number TEXT,
    name TEXT NOT NULL,
    client_type TEXT NOT NULL CHECK (client_type IN (
        'individual', 'corporation', 'llc', 'partnership', 'trust',
        'estate', 'government', 'non_profit', 'other'
    )),
    ein TEXT,
    is_active BOOLEAN DEFAULT TRUE,
    portal_enabled BOOLEAN DEFAULT FALSE,
    originating_attorney_id UUID REFERENCES staff(id),
    responsible_attorney_id UUID REFERENCES staff(id),
    tags TEXT[] DEFAULT '{}',
    contacts JSONB DEFAULT '[]',
    -- contacts example:
    -- [
    --   {"id": "uuid", "name": "Jane Smith", "email": "jane@acme.com",
    --    "phone": "555-0100", "role": "gc", "is_billing_contact": true,
    --    "is_portal_user": true, "portal_last_login": "2026-05-20T14:30:00Z"},
    --   {"id": "uuid", "name": "Bob Jones", "email": "bob@acme.com",
    --    "role": "ceo", "is_portal_user": false}
    -- ]
    billing_preferences JSONB DEFAULT '{}',
    -- billing_preferences example:
    -- {
    --   "requires_ledes": true, "ledes_format": "1998B",
    --   "requires_utbms": true, "payment_terms_days": 30,
    --   "billing_contact_email": "ap@acme.com",
    --   "rate_arrangement": "standard"
    -- }
    profile JSONB DEFAULT '{}',
    -- profile example:
    -- {
    --   "address": {"street": "...", "city": "...", "state": "CA", "zip": "94105"},
    --   "industry": "Technology",
    --   "notes": "Referred by Partner A"
    -- }
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_clients_firm ON clients(firm_id);
CREATE INDEX idx_clients_tags ON clients USING GIN (tags);
CREATE INDEX idx_clients_contacts ON clients USING GIN (contacts);
CREATE INDEX idx_clients_active ON clients(firm_id, is_active);
```

---

## Matters

```sql
CREATE TABLE matters (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    firm_id UUID NOT NULL REFERENCES firms(id),
    client_id UUID NOT NULL REFERENCES clients(id),
    matter_number TEXT NOT NULL,
    name TEXT NOT NULL,
    description TEXT,
    practice_area_code TEXT,
    status TEXT NOT NULL CHECK (status IN (
        'intake', 'open', 'pending', 'on_hold', 'closed', 'archived'
    )) DEFAULT 'intake',
    matter_type TEXT CHECK (matter_type IN (
        'litigation', 'transactional', 'advisory', 'regulatory',
        'ip', 'family', 'estate', 'criminal', 'real_estate', 'corporate', 'other'
    )),
    -- Fee arrangement
    fee_type TEXT CHECK (fee_type IN ('hourly', 'flat_fee', 'contingency', 'retainer', 'blended', 'hybrid')),
    fee_amount_cents BIGINT,
    contingency_pct NUMERIC(5,2),
    budget_cents BIGINT,
    budget_hours NUMERIC(7,2),
    -- Staff assignments
    responsible_attorney_id UUID REFERENCES staff(id),
    originating_attorney_id UUID REFERENCES staff(id),
    billing_attorney_id UUID REFERENCES staff(id),
    -- Dates
    date_opened DATE,
    date_closed DATE,
    statute_of_limitations DATE,
    tags TEXT[] DEFAULT '{}',
    -- AI profitability
    ai_profitability_score NUMERIC(5,2),
    realisation_rate_pct NUMERIC(5,2),
    court_info JSONB,
    -- court_info example:
    -- {
    --   "court_name": "US District Court, Northern District of California",
    --   "jurisdiction": "federal_nd_cal",
    --   "case_number": "3:26-cv-01234",
    --   "judge_name": "Hon. Jane Doe",
    --   "pacer_case_id": "123456"
    -- }
    parties JSONB DEFAULT '[]',
    -- parties example:
    -- [
    --   {"id": "uuid", "type": "plaintiff", "name": "Acme Corp",
    --    "organisation": "Acme Corporation", "email": "legal@acme.com"},
    --   {"id": "uuid", "type": "defendant", "name": "Widget Inc",
    --    "organisation": "Widget Inc"},
    --   {"id": "uuid", "type": "opposing_counsel", "name": "John Doe",
    --    "organisation": "Doe & Partners", "bar_number": "SBN-654321",
    --    "email": "jdoe@doepartners.com", "phone": "415-555-0200"},
    --   {"id": "uuid", "type": "judge", "name": "Hon. Jane Smith"}
    -- ]
    tasks JSONB DEFAULT '[]',
    -- tasks example:
    -- [
    --   {"id": "uuid", "step": 1, "name": "Conflict check", "status": "completed",
    --    "assigned_to": "uuid", "completed_at": "2026-01-10T09:00:00Z"},
    --   {"id": "uuid", "step": 2, "name": "Draft engagement letter",
    --    "status": "in_progress", "assigned_to": "uuid", "due_date": "2026-01-15"},
    --   {"id": "uuid", "step": 3, "name": "File complaint", "status": "not_started",
    --    "assigned_to": "uuid", "depends_on": 2}
    -- ]
    deadlines JSONB DEFAULT '[]',
    -- deadlines example:
    -- [
    --   {"id": "uuid", "name": "Answer due", "type": "filing_deadline",
    --    "due_date": "2026-03-15", "status": "upcoming", "priority": "high",
    --    "assigned_to": "uuid", "court_rule_ref": "FRCP 12(a)(1)",
    --    "ai_extracted": false, "reminder_days": [7, 3, 1]},
    --   {"id": "uuid", "name": "Discovery cutoff", "type": "discovery_deadline",
    --    "due_date": "2026-09-01", "status": "upcoming", "priority": "medium",
    --    "ai_extracted": true, "source_document": "scheduling_order.pdf"}
    -- ]
    engagement_letter JSONB,
    -- engagement_letter example:
    -- {
    --   "status": "signed", "document_id": "uuid",
    --   "fee_description": "Hourly at $450/hr partner, $300/hr associate",
    --   "scope": "Representation in Widget Inc v. Acme Corp...",
    --   "sent_at": "2026-01-05T10:00:00Z",
    --   "signatures": [
    --     {"signer": "Jane Smith (Client GC)", "signed_at": "2026-01-06T14:00:00Z",
    --      "ip_address": "203.0.113.1"}
    --   ]
    -- }
    conflict_check JSONB,
    -- conflict_check example:
    -- {
    --   "checked_by": "uuid", "check_date": "2026-01-04",
    --   "parties_checked": ["Acme Corp", "Widget Inc", "John Doe"],
    --   "result": "clear", "approved_by": "uuid", "approved_at": "2026-01-04T16:00:00Z"
    -- }
    notes TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (firm_id, matter_number)
);
CREATE INDEX idx_matters_firm ON matters(firm_id);
CREATE INDEX idx_matters_client ON matters(client_id);
CREATE INDEX idx_matters_status ON matters(firm_id, status);
CREATE INDEX idx_matters_tags ON matters USING GIN (tags);
CREATE INDEX idx_matters_parties ON matters USING GIN (parties);
CREATE INDEX idx_matters_deadlines ON matters USING GIN (deadlines);
CREATE INDEX idx_matters_tasks ON matters USING GIN (tasks);
CREATE INDEX idx_matters_responsible ON matters(responsible_attorney_id);
```

---

## Trust Accounting

```sql
CREATE TABLE trust_accounts (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    firm_id UUID NOT NULL REFERENCES firms(id),
    account_name TEXT NOT NULL,
    bank_name TEXT NOT NULL,
    account_number_last_four TEXT,
    jurisdiction TEXT NOT NULL,
    account_type TEXT NOT NULL CHECK (account_type IN ('iolta', 'escrow', 'cris')) DEFAULT 'iolta',
    currency TEXT DEFAULT 'USD',
    is_active BOOLEAN DEFAULT TRUE,
    bank_balance_cents BIGINT DEFAULT 0,
    book_balance_cents BIGINT DEFAULT 0,
    last_reconciled_at TIMESTAMPTZ,
    reconciliation_history JSONB DEFAULT '[]',
    -- reconciliation_history example:
    -- [
    --   {"date": "2026-04-30", "bank_balance": 150000, "book_balance": 150000,
    --    "client_ledger_total": 150000, "is_balanced": true,
    --    "reconciled_by": "uuid", "uncleared_deposits": 0, "uncleared_disbursements": 0},
    --   {"date": "2026-03-31", "bank_balance": 125000, "book_balance": 122500,
    --    "client_ledger_total": 122500, "is_balanced": false,
    --    "bank_to_book_diff": 2500, "uncleared_deposits": 2500,
    --    "reconciled_by": "uuid"}
    -- ]
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_trust_accounts_firm ON trust_accounts(firm_id);

CREATE TABLE trust_ledger_entries (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    trust_account_id UUID NOT NULL REFERENCES trust_accounts(id),
    client_id UUID NOT NULL REFERENCES clients(id),
    matter_id UUID REFERENCES matters(id),
    entry_type TEXT NOT NULL CHECK (entry_type IN (
        'deposit', 'disbursement', 'transfer_in', 'transfer_out',
        'fee_payment', 'expense_payment', 'refund', 'interest', 'bank_fee'
    )),
    amount_cents BIGINT NOT NULL,
    running_balance_cents BIGINT NOT NULL,
    description TEXT NOT NULL,
    check_number TEXT,
    payee TEXT,
    reference_number TEXT,
    invoice_id UUID REFERENCES invoices(id),
    cleared BOOLEAN DEFAULT FALSE,
    cleared_at TIMESTAMPTZ,
    entered_by_id UUID NOT NULL REFERENCES staff(id),
    approved_by_id UUID REFERENCES staff(id),
    transaction_date DATE NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_trust_ledger_account ON trust_ledger_entries(trust_account_id, transaction_date);
CREATE INDEX idx_trust_ledger_client ON trust_ledger_entries(client_id);
CREATE INDEX idx_trust_ledger_matter ON trust_ledger_entries(matter_id);
CREATE INDEX idx_trust_ledger_uncleared ON trust_ledger_entries(trust_account_id) WHERE cleared = FALSE;
```

---

## Time Entries

```sql
CREATE TABLE time_entries (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    firm_id UUID NOT NULL REFERENCES firms(id),
    staff_id UUID NOT NULL REFERENCES staff(id),
    matter_id UUID NOT NULL REFERENCES matters(id),
    date DATE NOT NULL,
    duration_hours NUMERIC(5,2) NOT NULL CHECK (duration_hours > 0),
    description TEXT NOT NULL,
    is_billable BOOLEAN DEFAULT TRUE,
    rate_cents BIGINT,
    amount_cents BIGINT,
    utbms_task_code TEXT,
    utbms_activity_code TEXT,
    status TEXT NOT NULL CHECK (status IN (
        'draft', 'ai_captured', 'reviewed', 'approved', 'invoiced', 'written_off'
    )) DEFAULT 'draft',
    source TEXT NOT NULL CHECK (source IN (
        'manual', 'timer', 'ai_passive', 'calendar_import'
    )) DEFAULT 'manual',
    ai_capture JSONB,
    -- ai_capture example:
    -- {
    --   "source_type": "email", "source_id": "msg-abc123",
    --   "confidence": 0.85, "detected_activity": "Reviewed opposing motion",
    --   "suggested_duration_hours": 0.50,
    --   "narrative": "Review and analysis of defendant's motion to dismiss"
    -- }
    invoice_id UUID REFERENCES invoices(id),
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_time_entries_firm_date ON time_entries(firm_id, date);
CREATE INDEX idx_time_entries_staff ON time_entries(staff_id, date);
CREATE INDEX idx_time_entries_matter ON time_entries(matter_id);
CREATE INDEX idx_time_entries_status ON time_entries(firm_id, status);
```

---

## Invoices

```sql
CREATE TABLE invoices (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    firm_id UUID NOT NULL REFERENCES firms(id),
    client_id UUID NOT NULL REFERENCES clients(id),
    matter_id UUID REFERENCES matters(id),
    invoice_number TEXT NOT NULL,
    status TEXT NOT NULL CHECK (status IN (
        'draft', 'ai_drafted', 'pending_review', 'sent', 'viewed',
        'partially_paid', 'paid', 'overdue', 'written_off', 'void'
    )) DEFAULT 'draft',
    issue_date DATE,
    due_date DATE,
    total_cents BIGINT NOT NULL DEFAULT 0,
    amount_paid_cents BIGINT DEFAULT 0,
    balance_due_cents BIGINT NOT NULL DEFAULT 0,
    currency TEXT DEFAULT 'USD',
    line_items JSONB NOT NULL DEFAULT '[]',
    -- line_items example:
    -- [
    --   {"type": "time", "time_entry_id": "uuid", "date": "2026-03-10",
    --    "timekeeper": "J. Partner", "timekeeper_id": "uuid",
    --    "description": "Review and analysis of opposing motion to dismiss",
    --    "hours": 2.50, "rate_cents": 45000, "amount_cents": 112500,
    --    "utbms_task": "L120", "utbms_activity": "A101"},
    --   {"type": "expense", "date": "2026-03-12",
    --    "description": "Filing fee - Motion for Summary Judgment",
    --    "amount_cents": 40000, "utbms_expense": "E101",
    --    "category": "filing_fee"}
    -- ]
    payments JSONB DEFAULT '[]',
    -- payments example:
    -- [
    --   {"id": "uuid", "amount_cents": 152500, "method": "trust_disbursement",
    --    "date": "2026-04-01", "trust_ledger_entry_id": "uuid",
    --    "reference": "Trust disbursement for Invoice 2026-0042"}
    -- ]
    ledes_exports JSONB DEFAULT '[]',
    -- ledes_exports example:
    -- [
    --   {"format": "1998B", "exported_at": "2026-04-02T10:00:00Z",
    --    "exported_by": "uuid", "submission_status": "accepted"}
    -- ]
    ai_narrative_applied BOOLEAN DEFAULT FALSE,
    notes TEXT,
    sent_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (firm_id, invoice_number)
);
CREATE INDEX idx_invoices_firm ON invoices(firm_id);
CREATE INDEX idx_invoices_client ON invoices(client_id);
CREATE INDEX idx_invoices_matter ON invoices(matter_id);
CREATE INDEX idx_invoices_status ON invoices(firm_id, status);
CREATE INDEX idx_invoices_line_items ON invoices USING GIN (line_items);
```

---

## Audit Log

```sql
CREATE TABLE audit_log (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    firm_id UUID NOT NULL,
    ce_source TEXT NOT NULL,
    ce_type TEXT NOT NULL,
    ce_time TIMESTAMPTZ NOT NULL DEFAULT now(),
    ce_specversion TEXT NOT NULL DEFAULT '1.0',
    actor_type TEXT NOT NULL CHECK (actor_type IN ('staff', 'client', 'system', 'ai', 'integration')),
    actor_id UUID,
    actor_ip INET,
    resource_type TEXT NOT NULL,
    resource_id UUID,
    action TEXT NOT NULL,
    detail JSONB,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (ce_time);

CREATE INDEX idx_audit_firm_time ON audit_log(firm_id, ce_time);
CREATE INDEX idx_audit_actor ON audit_log(actor_id, ce_time);
CREATE INDEX idx_audit_resource ON audit_log(resource_type, resource_id);
CREATE INDEX idx_audit_type ON audit_log(ce_type);
```

---

## Example Queries

### Three-way trust reconciliation

```sql
SELECT
    ta.account_name,
    ta.bank_balance_cents AS bank_balance,
    ta.book_balance_cents AS book_balance,
    COALESCE(cl.client_total_cents, 0) AS client_ledger_total,
    ta.bank_balance_cents - ta.book_balance_cents AS bank_to_book_diff,
    ta.book_balance_cents - COALESCE(cl.client_total_cents, 0) AS book_to_client_diff,
    COALESCE(uc.uncleared_cents, 0) AS uncleared_items
FROM trust_accounts ta
LEFT JOIN LATERAL (
    SELECT SUM(amount_cents) AS client_total_cents
    FROM trust_ledger_entries
    WHERE trust_account_id = ta.id
) cl ON TRUE
LEFT JOIN LATERAL (
    SELECT SUM(ABS(amount_cents)) AS uncleared_cents
    FROM trust_ledger_entries
    WHERE trust_account_id = ta.id AND cleared = FALSE
) uc ON TRUE
WHERE ta.firm_id = $1 AND ta.is_active = TRUE;
```

### Conflict search across all matter parties

```sql
SELECT m.matter_number, m.name, party->>'name' AS party_name,
       party->>'type' AS party_type, c.name AS client_name
FROM matters m
JOIN clients c ON c.id = m.client_id,
     jsonb_array_elements(m.parties) AS party
WHERE m.firm_id = $1
  AND party->>'name' ILIKE '%' || $2 || '%'
ORDER BY m.date_opened DESC;
```

### Upcoming deadlines across all matters

```sql
SELECT m.matter_number, m.name AS matter_name, c.name AS client_name,
       dl->>'name' AS deadline_name, (dl->>'due_date')::date AS due_date,
       dl->>'priority' AS priority, dl->>'type' AS deadline_type
FROM matters m
JOIN clients c ON c.id = m.client_id,
     jsonb_array_elements(m.deadlines) AS dl
WHERE m.firm_id = $1
  AND m.status = 'open'
  AND dl->>'status' = 'upcoming'
  AND (dl->>'due_date')::date BETWEEN CURRENT_DATE AND CURRENT_DATE + 30
ORDER BY (dl->>'due_date')::date;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Firm & Staff | 2 | firms (offices/practice_areas/templates/rules in JSONB), staff (profile in JSONB) |
| Client Management | 1 | clients (contacts/billing_preferences in JSONB) |
| Matters | 1 | matters (parties/tasks/deadlines/engagement_letter/conflict_check in JSONB) |
| Trust Accounting | 2 | trust_accounts (reconciliation history in JSONB), trust_ledger_entries |
| Time Tracking | 1 | time_entries (AI capture in JSONB) |
| Invoices | 1 | invoices (line_items/payments/LEDES exports in JSONB) |
| Audit | 1 | audit_log (partitioned, CloudEvents) |
| **Total** | **9** | |

---

## Key Design Decisions

1. **Trust accounting stays relational** — trust ledger entries and trust accounts are too compliance-critical to embed in JSONB. ABA Model Rule 1.15 requires precise, auditable per-client fund tracking. The `running_balance_cents` field on each ledger entry enables real-time balance verification.

2. **Reconciliation history embedded on trust accounts** — three-way reconciliation snapshots are always viewed in the context of a specific trust account and are append-only. Embedding them as a JSONB array avoids a separate table while preserving the reconciliation audit trail.

3. **Matter as a rich document** — parties, tasks, deadlines, engagement letter, and conflict check all live on the matter row. This makes the matter a self-contained unit that can be loaded in one query, which aligns with how attorneys think about their cases.

4. **Court rules as firm settings JSONB** — jurisdiction-specific deadline rules are stored in `firms.settings.court_rules`. When a trigger event occurs on a matter, the application generates deadline entries in `matters.deadlines` by looking up the applicable rules. This avoids a separate reference table.

5. **UTBMS codes as text fields** — rather than a reference table with foreign keys, UTBMS codes are stored as text strings on time entries and invoice line items. This simplifies the schema at the cost of application-layer validation. For firms that don't require UTBMS (most solo/small firms), the fields are simply NULL.

6. **Invoice line items embed timekeeper and UTBMS data** — each line item in the JSONB array carries the timekeeper name, UTBMS codes, and rate information needed for LEDES export. This means LEDES export can be generated from the invoice alone without joining to time entries.

7. **Conflict check embedded on matter** — conflict checks are always performed in the context of a specific matter/client. Embedding the check result on the matter keeps the compliance evidence with the matter record. Cross-matter conflict searches use a JSONB query against `parties`.

8. **AI passive capture as JSONB on time entries** — the `ai_capture` JSONB column stores source type, confidence, and AI-generated narrative without requiring additional columns or tables. Attorneys review AI-captured entries the same way they review manual entries.

9. **Payments embedded on invoices** — payments are always viewed in the context of their invoice. Trust disbursement payments carry a `trust_ledger_entry_id` reference that links back to the relational trust ledger, maintaining the audit chain.
