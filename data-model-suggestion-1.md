# Data Model Suggestion 1: Entity-Centric Normalized Relational

> Project: Law Firm Practice Management · Created: 2025-05-25

## Philosophy

This model gives every legal practice concept its own table with strict foreign key enforcement. Matters are the central entity, linking to clients, contacts, parties, time entries, expenses, documents, deadlines, and trust transactions. Trust accounting gets three dedicated tables — trust accounts, trust ledger entries, and trust reconciliations — enforcing the separation of client funds required by ABA Model Rule 1.15 at the database level.

UTBMS task, activity, and expense codes are stored in a reference table so that time entries and expenses can be validated against the correct code set. LEDES billing export is tracked in its own table, preserving the history of what was sent to which client and when. Court deadlines reference jurisdiction-specific rules, enabling the AI deadline intelligence feature.

The normalised approach ensures that trust accounting integrity is enforced by the database, not just the application. You cannot create a trust transaction without a valid trust account, and three-way reconciliation queries are standard SQL JOINs across trust_accounts, trust_ledger_entries, and the bank feed.

**Best for:** Firms with strict compliance requirements (IOLTA multi-state, corporate e-billing clients), where trust accounting integrity and audit trail completeness are non-negotiable.

**Trade-offs:**
- (+) Trust accounting enforced at the database level — no application bug can create orphaned trust transactions
- (+) UTBMS code validation via foreign keys ensures billing compliance
- (+) Three-way reconciliation is a straightforward SQL query
- (+) Court deadline rules are queryable and auditable
- (-) 27 tables is a large schema to maintain
- (-) Adding practice-area-specific fields requires schema migration
- (-) Complex matter queries span many JOINs

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| ABA Model Rule 1.15 | `trust_accounts`, `trust_ledger_entries`, `trust_reconciliations` enforce IOLTA fund separation |
| LEDES 1998B / XML 2.0 | `ledes_exports` tracks billing submissions; `invoice_line_items` carry UTBMS codes for LEDES field mapping |
| UTBMS | `utbms_codes` reference table with task, activity, and expense code sets; foreign keys on time entries and expenses |
| PACER / CM/ECF | `court_rules` and `matter_deadlines` model jurisdiction-specific deadline rules; PACER case references on matters |
| ISO 4217 | `currency_code` on invoices and trust accounts (default USD) |
| ISO 8601 | All timestamps as TIMESTAMPTZ; dates as DATE |
| OAuth 2.0 / OIDC | `integrations` table stores OAuth tokens for QBO, Xero, M365, Google |
| SOC 2 / ISO 27001 | `audit_log` provides continuous monitoring evidence |
| ABA Technology Competence | Encryption, MFA, audit logging enforced by platform architecture |
| CloudEvents | `audit_log` follows CloudEvents attribute naming |

---

## Firm & Staff

```sql
CREATE TABLE firms (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name TEXT NOT NULL,
    ein TEXT,
    bar_state TEXT,              -- primary state bar jurisdiction
    address JSONB,
    phone TEXT,
    website TEXT,
    default_hourly_rate_cents BIGINT,
    default_currency TEXT DEFAULT 'USD',
    fiscal_year_end_month INT CHECK (fiscal_year_end_month BETWEEN 1 AND 12) DEFAULT 12,
    iolta_jurisdictions TEXT[] DEFAULT '{}',  -- states where firm has trust accounts
    settings JSONB DEFAULT '{}',
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE offices (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    firm_id UUID NOT NULL REFERENCES firms(id),
    name TEXT NOT NULL,
    address JSONB,
    phone TEXT,
    bar_jurisdiction TEXT,       -- state bar jurisdiction for this office
    is_headquarters BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_offices_firm ON offices(firm_id);

CREATE TABLE staff (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    firm_id UUID NOT NULL REFERENCES firms(id),
    office_id UUID REFERENCES offices(id),
    email TEXT NOT NULL,
    full_name TEXT NOT NULL,
    role TEXT NOT NULL CHECK (role IN (
        'partner', 'of_counsel', 'associate', 'paralegal', 'legal_assistant',
        'bookkeeper', 'admin', 'intern'
    )),
    title TEXT,
    bar_number TEXT,
    bar_state TEXT,
    is_active BOOLEAN DEFAULT TRUE,
    hourly_rate_cents BIGINT,
    target_billable_hours_annual INT,
    can_sign_trust_checks BOOLEAN DEFAULT FALSE,
    origination_credit_pct NUMERIC(5,2) DEFAULT 100.0,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (firm_id, email)
);
CREATE INDEX idx_staff_firm ON staff(firm_id);
CREATE INDEX idx_staff_role ON staff(firm_id, role);

CREATE TABLE practice_areas (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    firm_id UUID NOT NULL REFERENCES firms(id),
    name TEXT NOT NULL,
    code TEXT NOT NULL,          -- short code like 'LIT', 'CORP', 'RE', 'IP', 'FAM'
    utbms_code_set TEXT CHECK (utbms_code_set IN (
        'litigation', 'ip', 'counseling', 'project', 'bankruptcy'
    )),
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (firm_id, code)
);
CREATE INDEX idx_practice_areas_firm ON practice_areas(firm_id);
```

---

## Clients & Contacts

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
    primary_contact_name TEXT,
    primary_contact_email TEXT,
    primary_contact_phone TEXT,
    address JSONB,
    is_active BOOLEAN DEFAULT TRUE,
    portal_enabled BOOLEAN DEFAULT FALSE,
    originating_attorney_id UUID REFERENCES staff(id),
    responsible_attorney_id UUID REFERENCES staff(id),
    billing_preferences JSONB DEFAULT '{}',
    -- billing_preferences example:
    -- {"requires_ledes": true, "ledes_format": "1998B", "requires_utbms": true,
    --  "billing_contact_email": "ap@client.com", "payment_terms_days": 30,
    --  "rate_arrangement": "standard"}
    notes TEXT,
    tags TEXT[] DEFAULT '{}',
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_clients_firm ON clients(firm_id);
CREATE INDEX idx_clients_tags ON clients USING GIN (tags);
CREATE INDEX idx_clients_active ON clients(firm_id, is_active);

CREATE TABLE client_contacts (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    client_id UUID NOT NULL REFERENCES clients(id),
    full_name TEXT NOT NULL,
    email TEXT,
    phone TEXT,
    role TEXT,                   -- e.g. 'ceo', 'gc', 'billing_contact', 'primary'
    is_billing_contact BOOLEAN DEFAULT FALSE,
    is_portal_user BOOLEAN DEFAULT FALSE,
    portal_last_login_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_client_contacts_client ON client_contacts(client_id);
```

---

## Matters

```sql
CREATE TABLE matters (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    firm_id UUID NOT NULL REFERENCES firms(id),
    client_id UUID NOT NULL REFERENCES clients(id),
    practice_area_id UUID REFERENCES practice_areas(id),
    matter_number TEXT NOT NULL,
    name TEXT NOT NULL,
    description TEXT,
    status TEXT NOT NULL CHECK (status IN (
        'intake', 'open', 'pending', 'on_hold', 'closed', 'archived'
    )) DEFAULT 'intake',
    matter_type TEXT CHECK (matter_type IN (
        'litigation', 'transactional', 'advisory', 'regulatory',
        'ip', 'family', 'estate', 'criminal', 'real_estate', 'corporate', 'other'
    )),
    -- Fee arrangement
    fee_type TEXT CHECK (fee_type IN (
        'hourly', 'flat_fee', 'contingency', 'retainer', 'blended', 'hybrid'
    )),
    fee_amount_cents BIGINT,           -- for flat/contingency
    contingency_pct NUMERIC(5,2),      -- for contingency
    budget_cents BIGINT,
    budget_hours NUMERIC(7,2),
    -- Court information
    court_name TEXT,
    court_jurisdiction TEXT,
    case_number TEXT,
    judge_name TEXT,
    pacer_case_id TEXT,                -- PACER case locator ID
    -- Dates
    date_opened DATE,
    date_closed DATE,
    statute_of_limitations DATE,
    -- Assignments
    responsible_attorney_id UUID REFERENCES staff(id),
    originating_attorney_id UUID REFERENCES staff(id),
    billing_attorney_id UUID REFERENCES staff(id),
    -- Profitability
    estimated_value_cents BIGINT,
    ai_profitability_score NUMERIC(5,2),  -- AI-predicted profitability
    realisation_rate_pct NUMERIC(5,2),
    -- Conflict check
    conflict_check_id UUID,            -- references conflict_checks(id)
    conflict_cleared BOOLEAN DEFAULT FALSE,
    tags TEXT[] DEFAULT '{}',
    notes TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (firm_id, matter_number)
);
CREATE INDEX idx_matters_firm ON matters(firm_id);
CREATE INDEX idx_matters_client ON matters(client_id);
CREATE INDEX idx_matters_status ON matters(firm_id, status);
CREATE INDEX idx_matters_practice ON matters(practice_area_id);
CREATE INDEX idx_matters_tags ON matters USING GIN (tags);
CREATE INDEX idx_matters_responsible ON matters(responsible_attorney_id);

CREATE TABLE matter_parties (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    matter_id UUID NOT NULL REFERENCES matters(id),
    party_type TEXT NOT NULL CHECK (party_type IN (
        'plaintiff', 'defendant', 'petitioner', 'respondent',
        'opposing_counsel', 'co_counsel', 'judge', 'witness',
        'expert_witness', 'mediator', 'arbitrator', 'other'
    )),
    name TEXT NOT NULL,
    organisation TEXT,
    email TEXT,
    phone TEXT,
    address JSONB,
    bar_number TEXT,            -- for attorneys
    notes TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_matter_parties_matter ON matter_parties(matter_id);
CREATE INDEX idx_matter_parties_name ON matter_parties(name);
```

---

## Trust Accounting (IOLTA)

```sql
CREATE TABLE trust_accounts (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    firm_id UUID NOT NULL REFERENCES firms(id),
    account_name TEXT NOT NULL,
    bank_name TEXT NOT NULL,
    account_number_last_four TEXT,  -- last 4 only
    routing_number TEXT,
    jurisdiction TEXT NOT NULL,     -- state bar jurisdiction governing this account
    account_type TEXT NOT NULL CHECK (account_type IN ('iolta', 'escrow', 'cris')) DEFAULT 'iolta',
    currency TEXT DEFAULT 'USD',
    is_active BOOLEAN DEFAULT TRUE,
    bank_balance_cents BIGINT DEFAULT 0,
    book_balance_cents BIGINT DEFAULT 0,
    last_reconciled_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_trust_accounts_firm ON trust_accounts(firm_id);
CREATE INDEX idx_trust_accounts_jurisdiction ON trust_accounts(jurisdiction);

CREATE TABLE trust_ledger_entries (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    trust_account_id UUID NOT NULL REFERENCES trust_accounts(id),
    client_id UUID NOT NULL REFERENCES clients(id),
    matter_id UUID REFERENCES matters(id),
    entry_type TEXT NOT NULL CHECK (entry_type IN (
        'deposit', 'disbursement', 'transfer_in', 'transfer_out',
        'fee_payment', 'expense_payment', 'refund', 'interest', 'bank_fee'
    )),
    amount_cents BIGINT NOT NULL,     -- positive for deposits, negative for disbursements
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

CREATE TABLE trust_reconciliations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    trust_account_id UUID NOT NULL REFERENCES trust_accounts(id),
    reconciliation_date DATE NOT NULL,
    bank_statement_balance_cents BIGINT NOT NULL,
    book_balance_cents BIGINT NOT NULL,
    client_ledger_total_cents BIGINT NOT NULL,  -- sum of all per-client balances
    -- Three-way reconciliation
    bank_to_book_difference_cents BIGINT DEFAULT 0,
    book_to_client_difference_cents BIGINT DEFAULT 0,
    is_balanced BOOLEAN NOT NULL DEFAULT FALSE,
    uncleared_deposits_cents BIGINT DEFAULT 0,
    uncleared_disbursements_cents BIGINT DEFAULT 0,
    reconciled_by_id UUID NOT NULL REFERENCES staff(id),
    notes TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_trust_recon_account ON trust_reconciliations(trust_account_id, reconciliation_date);
```

---

## UTBMS Codes & Time/Expenses

```sql
CREATE TABLE utbms_codes (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    code_set TEXT NOT NULL CHECK (code_set IN ('litigation', 'ip', 'counseling', 'project', 'bankruptcy')),
    code_type TEXT NOT NULL CHECK (code_type IN ('task', 'activity', 'expense')),
    code TEXT NOT NULL,
    description TEXT NOT NULL,
    is_active BOOLEAN DEFAULT TRUE,
    UNIQUE (code_set, code_type, code)
);
CREATE INDEX idx_utbms_codes_set ON utbms_codes(code_set, code_type);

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
    -- UTBMS codes for LEDES billing
    utbms_task_code_id UUID REFERENCES utbms_codes(id),
    utbms_activity_code_id UUID REFERENCES utbms_codes(id),
    status TEXT NOT NULL CHECK (status IN (
        'draft', 'ai_captured', 'reviewed', 'approved', 'invoiced', 'written_off'
    )) DEFAULT 'draft',
    source TEXT NOT NULL CHECK (source IN (
        'manual', 'timer', 'ai_passive', 'calendar_import'
    )) DEFAULT 'manual',
    -- AI passive capture
    ai_source_type TEXT,        -- 'email', 'document_edit', 'call', 'calendar'
    ai_source_id TEXT,          -- reference to source event
    ai_confidence NUMERIC(3,2),
    ai_narrative TEXT,          -- AI-generated invoice narrative
    invoice_id UUID REFERENCES invoices(id),
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_time_entries_firm_date ON time_entries(firm_id, date);
CREATE INDEX idx_time_entries_staff ON time_entries(staff_id, date);
CREATE INDEX idx_time_entries_matter ON time_entries(matter_id);
CREATE INDEX idx_time_entries_status ON time_entries(firm_id, status);
CREATE INDEX idx_time_entries_ai ON time_entries(firm_id, source) WHERE source = 'ai_passive';

CREATE TABLE expenses (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    firm_id UUID NOT NULL REFERENCES firms(id),
    staff_id UUID NOT NULL REFERENCES staff(id),
    matter_id UUID NOT NULL REFERENCES matters(id),
    date DATE NOT NULL,
    description TEXT NOT NULL,
    amount_cents BIGINT NOT NULL,
    is_billable BOOLEAN DEFAULT TRUE,
    utbms_expense_code_id UUID REFERENCES utbms_codes(id),
    category TEXT CHECK (category IN (
        'filing_fee', 'court_reporter', 'expert_witness', 'travel',
        'copying', 'postage', 'research', 'service_of_process', 'other'
    )),
    receipt_document_id UUID REFERENCES documents(id),
    status TEXT NOT NULL CHECK (status IN ('draft', 'approved', 'invoiced', 'written_off')) DEFAULT 'draft',
    invoice_id UUID REFERENCES invoices(id),
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_expenses_matter ON expenses(matter_id);
CREATE INDEX idx_expenses_staff ON expenses(staff_id, date);
```

---

## Invoicing & Payments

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
    subtotal_cents BIGINT NOT NULL DEFAULT 0,
    tax_cents BIGINT DEFAULT 0,
    total_cents BIGINT NOT NULL DEFAULT 0,
    amount_paid_cents BIGINT DEFAULT 0,
    balance_due_cents BIGINT NOT NULL DEFAULT 0,
    currency TEXT DEFAULT 'USD',
    payment_terms_days INT DEFAULT 30,
    -- LEDES export tracking
    requires_ledes BOOLEAN DEFAULT FALSE,
    ledes_format TEXT CHECK (ledes_format IN ('1998B', '1998BI', 'xml_2_0', 'api_v2')),
    -- AI
    ai_narrative_generated BOOLEAN DEFAULT FALSE,
    notes TEXT,
    sent_at TIMESTAMPTZ,
    paid_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (firm_id, invoice_number)
);
CREATE INDEX idx_invoices_firm ON invoices(firm_id);
CREATE INDEX idx_invoices_client ON invoices(client_id);
CREATE INDEX idx_invoices_matter ON invoices(matter_id);
CREATE INDEX idx_invoices_status ON invoices(firm_id, status);

CREATE TABLE invoice_line_items (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    invoice_id UUID NOT NULL REFERENCES invoices(id) ON DELETE CASCADE,
    line_type TEXT NOT NULL CHECK (line_type IN ('time', 'expense', 'flat_fee', 'adjustment', 'write_off', 'trust_payment')),
    time_entry_id UUID REFERENCES time_entries(id),
    expense_id UUID REFERENCES expenses(id),
    description TEXT NOT NULL,
    quantity NUMERIC(10,2) DEFAULT 1,
    rate_cents BIGINT,
    amount_cents BIGINT NOT NULL,
    -- UTBMS/LEDES fields
    utbms_task_code TEXT,
    utbms_activity_code TEXT,
    utbms_expense_code TEXT,
    timekeeper_id UUID REFERENCES staff(id),
    timekeeper_classification TEXT,    -- LEDES timekeeper classification
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_invoice_lines_invoice ON invoice_line_items(invoice_id);

CREATE TABLE payments (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    firm_id UUID NOT NULL REFERENCES firms(id),
    invoice_id UUID NOT NULL REFERENCES invoices(id),
    amount_cents BIGINT NOT NULL,
    payment_method TEXT CHECK (payment_method IN (
        'check', 'ach', 'credit_card', 'wire', 'trust_disbursement', 'lawpay', 'cash', 'other'
    )),
    payment_date DATE NOT NULL,
    reference_number TEXT,
    trust_ledger_entry_id UUID REFERENCES trust_ledger_entries(id),
    lawpay_transaction_id TEXT,
    stripe_payment_id TEXT,
    notes TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_payments_invoice ON payments(invoice_id);

CREATE TABLE ledes_exports (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    firm_id UUID NOT NULL REFERENCES firms(id),
    invoice_id UUID NOT NULL REFERENCES invoices(id),
    format TEXT NOT NULL CHECK (format IN ('1998B', '1998BI', 'xml_2_0', 'api_v2')),
    file_path TEXT,
    exported_by_id UUID REFERENCES staff(id),
    exported_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    submission_status TEXT CHECK (submission_status IN ('exported', 'submitted', 'accepted', 'rejected')),
    rejection_reason TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_ledes_exports_invoice ON ledes_exports(invoice_id);
```

---

## Documents

```sql
CREATE TABLE documents (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    firm_id UUID NOT NULL REFERENCES firms(id),
    client_id UUID REFERENCES clients(id),
    matter_id UUID REFERENCES matters(id),
    uploaded_by_id UUID REFERENCES staff(id),
    uploaded_by_contact_id UUID REFERENCES client_contacts(id),
    name TEXT NOT NULL,
    file_path TEXT NOT NULL,
    file_size_bytes BIGINT,
    mime_type TEXT,
    category TEXT CHECK (category IN (
        'pleading', 'motion', 'brief', 'contract', 'correspondence',
        'discovery', 'evidence', 'court_order', 'engagement_letter',
        'template', 'workpaper', 'billing', 'other'
    )),
    version INT DEFAULT 1,
    parent_document_id UUID REFERENCES documents(id),
    is_client_visible BOOLEAN DEFAULT FALSE,
    is_privileged BOOLEAN DEFAULT TRUE,
    checksum_sha256 TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_documents_firm ON documents(firm_id);
CREATE INDEX idx_documents_matter ON documents(matter_id);
CREATE INDEX idx_documents_category ON documents(firm_id, category);
```

---

## Court Deadlines & Calendaring

```sql
CREATE TABLE court_rules (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    jurisdiction TEXT NOT NULL,       -- state, federal circuit, or specific court
    court_name TEXT,
    rule_name TEXT NOT NULL,
    trigger_event TEXT NOT NULL,      -- e.g. 'complaint_filed', 'discovery_cutoff', 'motion_filed'
    days_offset INT NOT NULL,         -- days from trigger event
    calendar_type TEXT NOT NULL CHECK (calendar_type IN ('calendar_days', 'business_days', 'court_days')),
    deadline_type TEXT NOT NULL,      -- e.g. 'answer', 'discovery_response', 'motion_hearing'
    description TEXT,
    source_url TEXT,
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_court_rules_jurisdiction ON court_rules(jurisdiction);

CREATE TABLE matter_deadlines (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    matter_id UUID NOT NULL REFERENCES matters(id),
    court_rule_id UUID REFERENCES court_rules(id),
    name TEXT NOT NULL,
    description TEXT,
    deadline_type TEXT NOT NULL CHECK (deadline_type IN (
        'court_hearing', 'filing_deadline', 'discovery_deadline',
        'statute_of_limitations', 'response_due', 'trial_date',
        'mediation', 'arbitration', 'custom'
    )),
    due_date DATE NOT NULL,
    due_time TIME,
    status TEXT NOT NULL CHECK (status IN (
        'upcoming', 'at_risk', 'completed', 'continued', 'vacated'
    )) DEFAULT 'upcoming',
    priority TEXT CHECK (priority IN ('low', 'medium', 'high', 'critical')) DEFAULT 'medium',
    assigned_to_id UUID REFERENCES staff(id),
    reminder_days_before INT[] DEFAULT '{7, 3, 1}',
    completed_at TIMESTAMPTZ,
    ai_extracted BOOLEAN DEFAULT FALSE,    -- extracted by AI from court document
    source_document_id UUID REFERENCES documents(id),
    notes TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_deadlines_matter ON matter_deadlines(matter_id);
CREATE INDEX idx_deadlines_due ON matter_deadlines(due_date, status);
CREATE INDEX idx_deadlines_assigned ON matter_deadlines(assigned_to_id) WHERE status = 'upcoming';
```

---

## Workflow & Tasks

```sql
CREATE TABLE workflow_templates (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    firm_id UUID NOT NULL REFERENCES firms(id),
    practice_area_id UUID REFERENCES practice_areas(id),
    name TEXT NOT NULL,
    description TEXT,
    matter_type TEXT,
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_workflow_templates_firm ON workflow_templates(firm_id);

CREATE TABLE workflow_template_steps (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    template_id UUID NOT NULL REFERENCES workflow_templates(id) ON DELETE CASCADE,
    step_number INT NOT NULL,
    name TEXT NOT NULL,
    description TEXT,
    default_assignee_role TEXT,
    estimated_hours NUMERIC(5,2),
    depends_on_step INT,
    is_client_task BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (template_id, step_number)
);
CREATE INDEX idx_template_steps_template ON workflow_template_steps(template_id);

CREATE TABLE matter_tasks (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    matter_id UUID NOT NULL REFERENCES matters(id),
    template_step_id UUID REFERENCES workflow_template_steps(id),
    name TEXT NOT NULL,
    description TEXT,
    status TEXT NOT NULL CHECK (status IN (
        'not_started', 'in_progress', 'awaiting_client', 'completed', 'skipped'
    )) DEFAULT 'not_started',
    assigned_to_id UUID REFERENCES staff(id),
    due_date DATE,
    completed_at TIMESTAMPTZ,
    completed_by_id UUID REFERENCES staff(id),
    is_client_task BOOLEAN DEFAULT FALSE,
    priority TEXT CHECK (priority IN ('low', 'medium', 'high', 'critical')) DEFAULT 'medium',
    notes TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_matter_tasks_matter ON matter_tasks(matter_id);
CREATE INDEX idx_matter_tasks_assigned ON matter_tasks(assigned_to_id, status);
CREATE INDEX idx_matter_tasks_due ON matter_tasks(due_date) WHERE status NOT IN ('completed', 'skipped');
```

---

## Conflict of Interest

```sql
CREATE TABLE conflict_checks (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    firm_id UUID NOT NULL REFERENCES firms(id),
    client_id UUID REFERENCES clients(id),
    matter_id UUID REFERENCES matters(id),
    prospective_client_name TEXT,
    prospective_matter_name TEXT,
    checked_by_id UUID NOT NULL REFERENCES staff(id),
    check_date DATE NOT NULL,
    parties_checked TEXT[] NOT NULL DEFAULT '{}',
    result TEXT NOT NULL CHECK (result IN ('clear', 'conflict_found', 'requires_review', 'waiver_obtained')),
    conflicts_found JSONB DEFAULT '[]',
    -- conflicts_found example:
    -- [{"conflicting_matter_id": "uuid", "conflicting_party": "Acme Corp",
    --   "relationship": "current_client", "description": "Opposing party in matter 2024-0345"}]
    resolution TEXT,
    waiver_document_id UUID REFERENCES documents(id),
    approved_by_id UUID REFERENCES staff(id),
    approved_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_conflict_checks_firm ON conflict_checks(firm_id);
CREATE INDEX idx_conflict_checks_matter ON conflict_checks(matter_id);
CREATE INDEX idx_conflict_checks_parties ON conflict_checks USING GIN (parties_checked);
```

---

## Integrations & Audit Log

```sql
CREATE TABLE integrations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    firm_id UUID NOT NULL REFERENCES firms(id),
    provider TEXT NOT NULL CHECK (provider IN (
        'quickbooks_online', 'xero', 'gmail', 'microsoft365',
        'lawpay', 'stripe', 'docusign', 'pacer'
    )),
    status TEXT NOT NULL CHECK (status IN ('connected', 'disconnected', 'error', 'expired')) DEFAULT 'disconnected',
    oauth_access_token TEXT,
    oauth_refresh_token TEXT,
    token_expires_at TIMESTAMPTZ,
    external_tenant_id TEXT,
    scopes TEXT[],
    last_sync_at TIMESTAMPTZ,
    sync_error TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (firm_id, provider)
);
CREATE INDEX idx_integrations_firm ON integrations(firm_id);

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

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Firm & Staff | 4 | firms, offices, staff, practice_areas |
| Client Management | 2 | clients, client_contacts |
| Matters | 2 | matters, matter_parties |
| Trust Accounting | 3 | trust_accounts, trust_ledger_entries, trust_reconciliations |
| UTBMS & Time/Expenses | 3 | utbms_codes, time_entries, expenses |
| Invoicing & Payments | 4 | invoices, invoice_line_items, payments, ledes_exports |
| Documents | 1 | documents |
| Court Deadlines | 2 | court_rules, matter_deadlines |
| Workflow & Tasks | 3 | workflow_templates, workflow_template_steps, matter_tasks |
| Conflict of Interest | 1 | conflict_checks |
| Integrations & Audit | 2 | integrations, audit_log (partitioned) |
| **Total** | **27** | |

---

## Key Design Decisions

1. **Trust accounting as three separate tables** — `trust_accounts` (the bank account), `trust_ledger_entries` (per-client/matter transaction ledger), and `trust_reconciliations` (three-way reconciliation snapshots) enforce ABA Model Rule 1.15 at the schema level. The running balance on each ledger entry enables real-time balance checking.

2. **UTBMS codes as a reference table with foreign keys** — time entries and expenses reference `utbms_codes` via foreign key, ensuring only valid codes are assigned. The `code_set` field allows practice-area-specific code validation (litigation codes on litigation matters).

3. **LEDES export tracking** — `ledes_exports` preserves the history of billing submissions to corporate clients, including submission status and rejection reasons. This is separate from invoices because one invoice may be exported multiple times in different formats.

4. **Matter parties as a separate table** — parties (plaintiffs, defendants, opposing counsel, judges) are too numerous and varied to embed as JSONB. The separate table enables conflict-of-interest searches across all matters by party name.

5. **Court rules as reference data** — `court_rules` stores jurisdiction-specific deadline calculation rules (e.g., "answer due 21 calendar days after complaint served"). When a trigger event is entered on a matter, the system can auto-generate `matter_deadlines` by applying the appropriate rules.

6. **AI passive time capture tracked with source and confidence** — `time_entries` with `source = 'ai_passive'` carry `ai_source_type`, `ai_source_id`, and `ai_confidence` fields so attorneys can see what activity triggered the AI suggestion and assess its reliability before approving.

7. **Time entries use hours, not minutes** — legal billing universally uses fractional hours (0.10 = 6 minutes), not minutes. The `duration_hours` field with NUMERIC(5,2) aligns with industry convention and LEDES field requirements.

8. **Trust disbursements linked to payments** — when a client pays an invoice from trust, the `payment` record references the `trust_ledger_entry` that created the disbursement, maintaining the three-way link between invoice, payment, and trust ledger.

9. **Conflict checks reference party names in a text array** — `parties_checked` enables GIN-indexed searches across all conflict checks for a given party name, supporting the AI-powered NLP conflict checker.

10. **Practice areas carry UTBMS code set** — the `utbms_code_set` on `practice_areas` determines which UTBMS codes are valid for matters in that practice area, enforcing billing code discipline without manual selection.
