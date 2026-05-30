# Data Model Suggestion 3: Event-Sourced / Audit-First

> Project: Law Firm Practice Management · Created: 2025-05-25

## Philosophy

This model treats the immutable event store as the single source of truth. Every state change — a trust deposit made, a time entry logged, a court deadline extracted by AI, a conflict check cleared — is appended as an event. Read models (materialised views prefixed `rm_`) are projected from events to serve operational queries. CQRS separates the write path (append to event store) from the read path (query read models).

For a law firm practice management platform, event sourcing is extraordinarily well-suited: trust accounting requires a tamper-evident ledger that can be reconstructed from first principles. Bar disciplinary proceedings often require demonstrating exactly what happened and when. The ABA technology competence obligation demands defensible audit trails. Rather than building these compliance features on top of mutable tables, this architecture makes compliance the foundation.

The complete event history also powers the AI features: passive time capture events can be replayed to detect patterns of uncaptured billable work, matter profitability can be predicted by replaying billing and realisation patterns from similar past matters, and court deadline intelligence can learn from the history of how deadlines were set and met.

**Best for:** Firms with high compliance exposure (litigation, trust-heavy practices), platforms where trust accounting auditability and AI-powered analytics on historical patterns are core differentiators.

**Trade-offs:**
- (+) Trust accounting is immutable by construction — every deposit and disbursement is an event that cannot be altered
- (+) Three-way reconciliation can be recomputed at any historical point in time
- (+) Complete matter timeline satisfies bar disciplinary evidence requirements
- (+) AI analytics can process the full event history for pattern detection
- (-) Read models must be maintained and kept in sync with event projections
- (-) Simple queries (current trust balance) require read models rather than direct lookups
- (-) Event replay for large trust accounts requires snapshotting for performance
- (-) Developers must understand CQRS patterns

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| ABA Model Rule 1.15 | The event store IS the trust ledger — every deposit, disbursement, and transfer is an immutable event |
| LEDES 1998B / XML 2.0 | `invoice.*` events carry UTBMS codes in event_data; LEDES export generated from invoice stream replay |
| UTBMS | UTBMS task/activity/expense codes stored in time entry and expense event_data |
| PACER / CM/ECF | `matter.court_info_set` and `deadline.*` events track court data lifecycle |
| SOC 2 / ISO 27001 | The event store provides continuous monitoring evidence by construction |
| ABA Technology Competence | Immutable event log satisfies the duty to maintain records of client property |
| CloudEvents | Every event follows CloudEvents 1.0 attribute structure |
| GDPR | `client.data_deletion_requested` events; event replay enables data subject access reports |

---

## Event Store Infrastructure

```sql
CREATE TABLE event_store (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    stream_type TEXT NOT NULL,
    stream_id UUID NOT NULL,
    event_type TEXT NOT NULL,
    event_data JSONB NOT NULL,
    metadata JSONB NOT NULL DEFAULT '{}',
    ce_source TEXT NOT NULL,
    ce_type TEXT NOT NULL,
    ce_time TIMESTAMPTZ NOT NULL DEFAULT now(),
    ce_specversion TEXT NOT NULL DEFAULT '1.0',
    actor_type TEXT NOT NULL CHECK (actor_type IN ('staff', 'client', 'system', 'ai', 'integration')),
    actor_id UUID,
    actor_ip INET,
    sequence_number BIGINT NOT NULL,
    global_position BIGSERIAL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (stream_id, sequence_number)
) PARTITION BY RANGE (ce_time);

CREATE INDEX idx_events_stream ON event_store(stream_id, sequence_number);
CREATE INDEX idx_events_type ON event_store(event_type, ce_time);
CREATE INDEX idx_events_global ON event_store(global_position);
CREATE INDEX idx_events_actor ON event_store(actor_id, ce_time);

CREATE TABLE event_store_2026h1 PARTITION OF event_store
    FOR VALUES FROM ('2026-01-01') TO ('2026-07-01');
CREATE TABLE event_store_2026h2 PARTITION OF event_store
    FOR VALUES FROM ('2026-07-01') TO ('2027-01-01');

CREATE TABLE stream_snapshots (
    stream_id UUID NOT NULL,
    stream_type TEXT NOT NULL,
    snapshot_data JSONB NOT NULL,
    last_sequence_number BIGINT NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (stream_id, last_sequence_number)
);

CREATE TABLE projection_checkpoints (
    projection_name TEXT PRIMARY KEY,
    last_global_position BIGINT NOT NULL DEFAULT 0,
    last_updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## Event Type Catalogue

### Firm Events (`stream_type: 'firm'`)
- `firm.created`, `firm.settings_updated`
- `firm.practice_area_added`, `firm.practice_area_updated`
- `firm.workflow_template_created`, `firm.workflow_template_updated`
- `firm.court_rule_added`, `firm.court_rule_updated`
- `firm.integration_connected`, `firm.integration_disconnected`, `firm.integration_synced`

### Staff Events (`stream_type: 'staff'`)
- `staff.created`, `staff.updated`, `staff.deactivated`
- `staff.bar_admission_updated` — bar number, state changes
- `staff.rate_changed` — hourly rate updated

### Client Events (`stream_type: 'client'`)
- `client.created`, `client.updated`, `client.deactivated`
- `client.contact_added`, `client.contact_updated`, `client.contact_removed`
- `client.portal_enabled`, `client.portal_login`
- `client.billing_preferences_set` — LEDES requirement, payment terms

### Matter Events (`stream_type: 'matter'`)
- `matter.created`, `matter.updated`, `matter.closed`, `matter.reopened`, `matter.archived`
- `matter.staff_assigned` — responsible, originating, billing attorney
- `matter.fee_arrangement_set` — fee type, amount, contingency percentage
- `matter.court_info_set` — court, case number, judge, PACER case ID
- **Party events:**
  - `matter.party_added`, `matter.party_updated`, `matter.party_removed`
- **Engagement letter events:**
  - `matter.engagement_letter_drafted`, `matter.engagement_letter_sent`
  - `matter.engagement_letter_signed`, `matter.engagement_letter_declined`
- **Task events:**
  - `matter.task_created`, `matter.task_assigned`
  - `matter.task_started`, `matter.task_completed`, `matter.task_blocked`
  - `matter.client_task_sent`, `matter.client_task_completed`

### Conflict Check Events (`stream_type: 'conflict'`)
- `conflict.check_initiated` — parties to check, requested by
- `conflict.ai_scan_completed` — AI-powered NLP scan results
- `conflict.clear` — no conflicts found
- `conflict.conflict_found` — with conflicting matter/party details
- `conflict.waiver_obtained` — waiver document reference
- `conflict.approved` — partner approval of conflict resolution

### Trust Account Events (`stream_type: 'trust_account'`)
- `trust.deposit_received` — client funds received
- `trust.disbursement_issued` — funds disbursed (fee payment, expense, refund)
- `trust.transfer_in`, `trust.transfer_out` — inter-account transfers
- `trust.fee_payment_applied` — trust funds applied to invoice
- `trust.expense_payment_applied`
- `trust.interest_credited`, `trust.bank_fee_charged`
- `trust.deposit_cleared`, `trust.disbursement_cleared` — bank clearing
- `trust.reconciliation_completed` — three-way reconciliation snapshot
- `trust.low_balance_alert` — client trust balance below threshold
- `trust.overdraft_prevented` — disbursement blocked due to insufficient funds

### Time Entry Events (`stream_type: 'time_entry'`)
- `time_entry.logged` — manual, timer, or calendar import
- `time_entry.ai_captured` — passive AI capture with source and confidence
- `time_entry.ai_capture_accepted`, `time_entry.ai_capture_modified`, `time_entry.ai_capture_rejected`
- `time_entry.reviewed`, `time_entry.approved`
- `time_entry.narrative_ai_generated` — AI-generated invoice narrative
- `time_entry.invoiced`, `time_entry.written_off`

### Expense Events (`stream_type: 'expense'`)
- `expense.recorded`, `expense.approved`, `expense.invoiced`, `expense.written_off`

### Invoice Events (`stream_type: 'invoice'`)
- `invoice.created`, `invoice.ai_drafted`
- `invoice.line_item_added`, `invoice.line_item_removed`
- `invoice.narrative_ai_applied` — AI narratives applied to line items
- `invoice.reviewed`, `invoice.sent`, `invoice.viewed`
- `invoice.payment_received` — with method, amount, trust_ledger reference
- `invoice.partially_paid`, `invoice.paid`
- `invoice.overdue`, `invoice.reminder_sent`
- `invoice.written_off`, `invoice.voided`
- `invoice.ledes_exported` — with format, submission result

### Deadline Events (`stream_type: 'deadline'`)
- `deadline.created` — manually entered
- `deadline.ai_extracted` — AI parsed from court document
- `deadline.ai_extraction_confirmed`, `deadline.ai_extraction_rejected`
- `deadline.rule_applied` — auto-generated from court rules
- `deadline.reminder_sent` — with days-before count
- `deadline.completed`, `deadline.continued`, `deadline.vacated`
- `deadline.missed` — critical compliance event

### Document Events (`stream_type: 'document'`)
- `document.uploaded`, `document.version_created`
- `document.accessed`, `document.downloaded`
- `document.shared_with_client`, `document.privilege_marked`
- `document.ai_parsed` — AI extracted metadata from document

### Portal Events (`stream_type: 'portal'`)
- `portal.message_sent`, `portal.message_received`, `portal.message_read`
- `portal.document_uploaded_by_client`
- `portal.payment_submitted`

### AI Events (`stream_type: 'ai'`)
- `ai.time_captured` — passive time detection
- `ai.deadline_extracted` — court document parsing
- `ai.invoice_narrative_generated` — narrative from time entries
- `ai.conflict_scanned` — NLP conflict check
- `ai.profitability_forecast` — matter profitability prediction
- `ai.billing_leakage_detected` — unbilled work identified

---

## Read Models

### rm_matters — Matter Dashboard

```sql
CREATE TABLE rm_matters (
    matter_id UUID PRIMARY KEY,
    firm_id UUID NOT NULL,
    client_id UUID NOT NULL,
    client_name TEXT NOT NULL,
    matter_number TEXT NOT NULL,
    name TEXT NOT NULL,
    practice_area TEXT,
    status TEXT NOT NULL,
    matter_type TEXT,
    fee_type TEXT,
    fee_amount_cents BIGINT,
    budget_cents BIGINT,
    budget_hours NUMERIC(7,2),
    -- Staff
    responsible_attorney TEXT,
    originating_attorney TEXT,
    billing_attorney TEXT,
    -- Court
    court_name TEXT,
    case_number TEXT,
    judge_name TEXT,
    -- Progress
    task_summary JSONB,
    -- {"total": 8, "completed": 5, "in_progress": 2, "blocked": 1}
    party_count INT DEFAULT 0,
    -- Dates
    date_opened DATE,
    statute_of_limitations DATE,
    -- Billing summary
    total_time_hours NUMERIC(7,2) DEFAULT 0,
    total_billed_cents BIGINT DEFAULT 0,
    total_collected_cents BIGINT DEFAULT 0,
    outstanding_balance_cents BIGINT DEFAULT 0,
    trust_balance_cents BIGINT DEFAULT 0,
    realisation_rate_pct NUMERIC(5,2),
    -- AI
    ai_profitability_score NUMERIC(5,2),
    -- Compliance
    conflict_cleared BOOLEAN DEFAULT FALSE,
    engagement_letter_status TEXT,
    -- Deadlines
    next_deadline JSONB,
    -- {"name": "Answer due", "due_date": "2026-03-15", "days_remaining": 12}
    overdue_deadlines INT DEFAULT 0,
    tags TEXT[],
    last_activity_at TIMESTAMPTZ,
    last_event_id UUID,
    projected_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_rm_matters_firm ON rm_matters(firm_id);
CREATE INDEX idx_rm_matters_client ON rm_matters(client_id);
CREATE INDEX idx_rm_matters_status ON rm_matters(firm_id, status);
CREATE INDEX idx_rm_matters_tags ON rm_matters USING GIN (tags);
```

### rm_trust_ledger — Trust Account Balances

```sql
CREATE TABLE rm_trust_ledger (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    trust_account_id UUID NOT NULL,
    firm_id UUID NOT NULL,
    client_id UUID NOT NULL,
    client_name TEXT NOT NULL,
    matter_id UUID,
    matter_name TEXT,
    -- Balances
    current_balance_cents BIGINT NOT NULL DEFAULT 0,
    total_deposits_cents BIGINT DEFAULT 0,
    total_disbursements_cents BIGINT DEFAULT 0,
    uncleared_deposits_cents BIGINT DEFAULT 0,
    uncleared_disbursements_cents BIGINT DEFAULT 0,
    -- Recent transactions
    recent_transactions JSONB DEFAULT '[]',
    -- [{"type": "deposit", "amount": 500000, "date": "2026-03-01",
    --   "description": "Retainer deposit", "cleared": true},
    --  {"type": "fee_payment", "amount": -112500, "date": "2026-03-15",
    --   "description": "Payment for Invoice 2026-0042", "invoice_id": "uuid"}]
    -- Reconciliation
    last_reconciled_at TIMESTAMPTZ,
    last_reconciliation_balanced BOOLEAN,
    -- Account info
    account_name TEXT NOT NULL,
    bank_name TEXT NOT NULL,
    jurisdiction TEXT NOT NULL,
    last_event_id UUID,
    projected_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (trust_account_id, client_id, matter_id)
);
CREATE INDEX idx_rm_trust_firm ON rm_trust_ledger(firm_id);
CREATE INDEX idx_rm_trust_account ON rm_trust_ledger(trust_account_id);
CREATE INDEX idx_rm_trust_client ON rm_trust_ledger(client_id);
CREATE INDEX idx_rm_trust_balance ON rm_trust_ledger(current_balance_cents);
```

### rm_trust_reconciliation — Three-Way Reconciliation

```sql
CREATE TABLE rm_trust_reconciliation (
    trust_account_id UUID PRIMARY KEY,
    firm_id UUID NOT NULL,
    account_name TEXT NOT NULL,
    bank_name TEXT NOT NULL,
    jurisdiction TEXT NOT NULL,
    -- Three-way figures (real-time)
    bank_balance_cents BIGINT NOT NULL DEFAULT 0,
    book_balance_cents BIGINT NOT NULL DEFAULT 0,
    client_ledger_total_cents BIGINT NOT NULL DEFAULT 0,
    -- Differences
    bank_to_book_diff_cents BIGINT DEFAULT 0,
    book_to_client_diff_cents BIGINT DEFAULT 0,
    is_balanced BOOLEAN DEFAULT FALSE,
    -- Uncleared items
    uncleared_deposit_count INT DEFAULT 0,
    uncleared_deposit_cents BIGINT DEFAULT 0,
    uncleared_disbursement_count INT DEFAULT 0,
    uncleared_disbursement_cents BIGINT DEFAULT 0,
    -- Per-client breakdown
    client_balances JSONB DEFAULT '[]',
    -- [{"client_id": "uuid", "client_name": "Acme Corp",
    --   "balance_cents": 50000, "matter_count": 2}]
    -- History
    last_reconciled_at TIMESTAMPTZ,
    reconciliation_history JSONB DEFAULT '[]',
    last_event_id UUID,
    projected_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_rm_recon_firm ON rm_trust_reconciliation(firm_id);
```

### rm_staff_billing — Attorney Billing Dashboard

```sql
CREATE TABLE rm_staff_billing (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    staff_id UUID NOT NULL,
    firm_id UUID NOT NULL,
    month DATE NOT NULL,            -- first of month
    full_name TEXT NOT NULL,
    role TEXT NOT NULL,
    hourly_rate_cents BIGINT,
    target_hours NUMERIC(7,2),
    -- Hours
    billable_hours NUMERIC(7,2) DEFAULT 0,
    non_billable_hours NUMERIC(7,2) DEFAULT 0,
    total_hours NUMERIC(7,2) DEFAULT 0,
    -- Billing
    billed_cents BIGINT DEFAULT 0,
    collected_cents BIGINT DEFAULT 0,
    written_off_cents BIGINT DEFAULT 0,
    realisation_rate_pct NUMERIC(5,2),
    utilisation_pct NUMERIC(5,2),
    -- AI time capture
    ai_captured_hours NUMERIC(7,2) DEFAULT 0,
    ai_capture_accepted_hours NUMERIC(7,2) DEFAULT 0,
    ai_capture_rejected_hours NUMERIC(7,2) DEFAULT 0,
    -- Matters
    active_matters INT DEFAULT 0,
    -- Breakdown
    by_matter JSONB DEFAULT '[]',
    -- [{"matter_id": "uuid", "matter_number": "2026-0042", "hours": 12.5,
    --   "billed_cents": 562500, "collected_cents": 562500}]
    last_event_id UUID,
    projected_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (staff_id, month)
);
CREATE INDEX idx_rm_billing_firm ON rm_staff_billing(firm_id, month);
CREATE INDEX idx_rm_billing_staff ON rm_staff_billing(staff_id, month);
```

### rm_invoices — Invoice Lifecycle

```sql
CREATE TABLE rm_invoices (
    invoice_id UUID PRIMARY KEY,
    firm_id UUID NOT NULL,
    client_id UUID NOT NULL,
    client_name TEXT NOT NULL,
    matter_id UUID,
    matter_name TEXT,
    invoice_number TEXT NOT NULL,
    status TEXT NOT NULL,
    issue_date DATE,
    due_date DATE,
    total_cents BIGINT,
    amount_paid_cents BIGINT,
    balance_due_cents BIGINT,
    currency TEXT DEFAULT 'USD',
    -- LEDES
    requires_ledes BOOLEAN DEFAULT FALSE,
    ledes_format TEXT,
    ledes_last_exported_at TIMESTAMPTZ,
    ledes_submission_status TEXT,
    -- Timeline
    timeline JSONB DEFAULT '[]',
    -- [{"event": "created", "at": "...", "by": "..."},
    --  {"event": "ai_narrative_applied", "at": "...", "entries_updated": 5},
    --  {"event": "sent", "at": "...", "by": "..."},
    --  {"event": "payment_received", "at": "...", "amount_cents": 150000,
    --   "method": "trust_disbursement"}]
    days_outstanding INT,
    is_overdue BOOLEAN DEFAULT FALSE,
    last_event_id UUID,
    projected_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_rm_inv_firm ON rm_invoices(firm_id);
CREATE INDEX idx_rm_inv_client ON rm_invoices(client_id);
CREATE INDEX idx_rm_inv_status ON rm_invoices(firm_id, status);
CREATE INDEX idx_rm_inv_overdue ON rm_invoices(firm_id) WHERE is_overdue = TRUE;
```

### rm_firm_dashboard — Firm-Wide KPIs

```sql
CREATE TABLE rm_firm_dashboard (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    firm_id UUID NOT NULL,
    snapshot_date DATE NOT NULL,
    -- Matter metrics
    open_matters INT DEFAULT 0,
    matters_opened_this_month INT DEFAULT 0,
    matters_closed_this_month INT DEFAULT 0,
    -- Billing metrics
    wip_cents BIGINT DEFAULT 0,
    billed_this_month_cents BIGINT DEFAULT 0,
    collected_this_month_cents BIGINT DEFAULT 0,
    ar_outstanding_cents BIGINT DEFAULT 0,
    ar_over_90_days_cents BIGINT DEFAULT 0,
    realisation_rate_pct NUMERIC(5,2),
    collection_rate_pct NUMERIC(5,2),
    -- Staff metrics
    avg_utilisation_pct NUMERIC(5,2),
    total_billable_hours_this_month NUMERIC(7,1),
    -- Trust metrics
    total_trust_balance_cents BIGINT DEFAULT 0,
    trust_accounts_balanced INT DEFAULT 0,
    trust_accounts_unbalanced INT DEFAULT 0,
    -- AI metrics
    ai_time_captured_hours NUMERIC(7,1) DEFAULT 0,
    ai_time_accepted_hours NUMERIC(7,1) DEFAULT 0,
    ai_deadlines_extracted INT DEFAULT 0,
    ai_narratives_generated INT DEFAULT 0,
    -- Compliance
    overdue_deadlines INT DEFAULT 0,
    pending_conflict_checks INT DEFAULT 0,
    unsigned_engagement_letters INT DEFAULT 0,
    last_event_id UUID,
    projected_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (firm_id, snapshot_date)
);
CREATE INDEX idx_rm_dash_firm ON rm_firm_dashboard(firm_id, snapshot_date);
```

---

## Event-Driven Automation Patterns

### Real-Time Three-Way Trust Reconciliation
Every `trust.deposit_received`, `trust.disbursement_issued`, `trust.deposit_cleared`, and `trust.disbursement_cleared` event triggers an update to `rm_trust_reconciliation`. The three-way balance is recomputed in real time rather than as a periodic batch process. When `is_balanced` transitions to FALSE, a `trust.reconciliation_out_of_balance` alert fires.

### Trust Overdraft Prevention
Before projecting a `trust.disbursement_issued` event, the projection checks the client's `rm_trust_ledger` balance. If the disbursement would create a negative balance, the event is rejected and `trust.overdraft_prevented` is emitted instead, satisfying ABA Model Rule 1.15's prohibition on commingling.

### AI Passive Time Capture
The AI system emits `ai.time_captured` events from email activity, document edits, and calendar events. These are projected into the `time_entry` stream as `time_entry.ai_captured` events with confidence scores. Attorneys review them in the `rm_staff_billing` read model and emit `time_entry.ai_capture_accepted` or `time_entry.ai_capture_rejected`.

### Court Deadline Intelligence
When `document.uploaded` fires for a court filing, the AI parser emits `ai.deadline_extracted` events with proposed deadlines. Attorneys confirm or reject via `deadline.ai_extraction_confirmed` or `deadline.ai_extraction_rejected`. Confirmed deadlines update `rm_matters.next_deadline`.

### Conflict Check Automation
When `matter.created` fires, the system emits `conflict.check_initiated` with all parties from the matter. The AI NLP scanner processes the parties against all existing `matter.party_added` events and emits `conflict.ai_scan_completed` with results. A partner reviews and emits `conflict.clear` or `conflict.conflict_found`.

### Invoice LEDES Auto-Generation
When `invoice.sent` fires for a client whose billing preferences include `requires_ledes: true`, the system replays the invoice stream to extract line items with UTBMS codes and emits `invoice.ledes_exported` with the generated file.

### Matter Profitability Forecasting
When `matter.created` fires, the AI projection analyses historical events from similar matters (same practice area, fee type, client type) to emit `ai.profitability_forecast` with predicted realisation rate, hours, and profitability score.

### Billing Leakage Detection
A periodic projection analyses `time_entry.logged` events against `invoice.created` events to identify matters with significant uninvoiced time. When detected, `ai.billing_leakage_detected` fires with the matter, hours, and estimated value.

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Event Infrastructure | 3 | event_store (partitioned), stream_snapshots, projection_checkpoints |
| Read Model: Matters | 1 | rm_matters (tasks, deadlines, billing, compliance) |
| Read Model: Trust Ledger | 1 | rm_trust_ledger (per-client/matter balances) |
| Read Model: Trust Reconciliation | 1 | rm_trust_reconciliation (real-time three-way) |
| Read Model: Staff | 1 | rm_staff_billing (monthly with AI capture tracking) |
| Read Model: Invoices | 1 | rm_invoices (timeline, LEDES tracking) |
| Read Model: Firm KPIs | 1 | rm_firm_dashboard (daily snapshot) |
| **Total** | **9** | 3 infrastructure + 6 read models |

---

## Key Design Decisions

1. **Trust accounting as events, not mutable rows** — every deposit, disbursement, and transfer is an immutable event. Trust balances cannot be altered after the fact; they can only be corrected by appending new events. This is the strongest possible compliance posture for ABA Model Rule 1.15.

2. **Dedicated trust reconciliation read model** — `rm_trust_reconciliation` provides real-time three-way reconciliation figures (bank balance, book balance, client ledger total) that update with every trust event. This replaces the traditional periodic reconciliation report with continuous compliance monitoring.

3. **Overdraft prevention as an event invariant** — the trust projection enforces a business rule that no disbursement event can reduce a client's balance below zero. Attempted overdrafts emit `trust.overdraft_prevented` events instead, creating an auditable record of the safeguard in action.

4. **Separate trust ledger and trust reconciliation read models** — `rm_trust_ledger` tracks per-client/per-matter balances (the detailed view), while `rm_trust_reconciliation` tracks the three-way account-level totals (the compliance view). Both are projected from the same trust events but serve different audiences (attorneys vs. bookkeepers/auditors).

5. **AI passive time capture as first-class events** — AI-captured time entries are events in their own right, not side effects. The `ai_captured → confirmed/rejected` lifecycle is fully traceable, enabling analytics on AI capture accuracy and attorney acceptance rates.

6. **Conflict check as a separate stream type** — conflict checks span multiple matters and clients, so they have their own stream. The `conflict.check_initiated → ai_scan_completed → clear/conflict_found → approved` lifecycle creates a complete audit trail for ethics compliance.

7. **Matter profitability from event replay** — rather than storing a static profitability estimate, the AI replays historical billing events from comparable matters to generate predictions. As more matters are processed, predictions improve automatically because the event history grows.

8. **LEDES export as an event** — `invoice.ledes_exported` captures exactly what was exported, when, and in what format. If a corporate client rejects a LEDES submission, the rejection reason is captured as a subsequent event, creating a complete billing submission audit trail.

9. **Monthly staff billing read model** — `rm_staff_billing` aggregates by month rather than by week (as in accounting projects) because legal billing cycles are monthly. The `by_matter` breakdown enables partner compensation and origination tracking without additional tables.

10. **Firm dashboard includes trust and AI metrics** — `rm_firm_dashboard` surfaces trust balance totals and reconciliation status alongside traditional billing KPIs, making trust compliance visible at the firm management level. AI metrics (hours captured, deadlines extracted) demonstrate ROI of the AI features.
