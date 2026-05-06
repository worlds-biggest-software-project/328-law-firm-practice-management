# Standards & API Reference

> Project: Law Firm Practice Management · Generated: 2026-05-03

## Industry Standards & Specifications

### Legal Industry Standards

**LEDES (Legal Electronic Data Exchange Standard)**
- Maintained by: LEDES Oversight Committee (LOC) — international, voluntary, not-for-profit
- Official URL: https://ledes.org/
- Specifications: LEDES 1998B (pipe-delimited plain text, most common in US), LEDES 1998BI (international variant), LEDES XML 2.0 (XML format ratified 2006), LEDES API v2 (JSON-based machine-logic invoice structure)
- Relevance: The de-facto standard for electronic billing submission between law firms and corporate/insurance clients. Any platform targeting mid-to-large firm clients must export invoices in LEDES format.

**UTBMS (Uniform Task-Based Management System)**
- Maintained by: LEDES Oversight Committee (formerly ABA Section of Litigation / ACCA)
- Official URL: https://utbms.com/ and https://ledes.org/
- Wikipedia: https://en.wikipedia.org/wiki/Uniform_Task-Based_Management_System
- Code sets: Litigation, Intellectual Property, Counseling, Project, and Bankruptcy; each set contains Task Codes, Activity Codes, and Expense Codes
- Relevance: Standardised task and activity codes required by corporate clients and insurance carriers on LEDES invoices. Practice management software must support UTBMS code assignment on time entries.

**ABA Model Rule 1.15 — Safekeeping Property (IOLTA)**
- Source: American Bar Association
- URL: https://www.americanbar.org/groups/professional_responsibility/publications/model_rules_of_professional_conduct/rule_1_15_safekeeping_property/
- Relevance: Requires attorneys to hold client funds in separate IOLTA (Interest on Lawyer Trust Accounts) trust accounts, never commingled with operating funds. Practice management software must enforce this separation, provide per-client and per-matter trust ledgers, and support three-way reconciliation reporting.

**State Bar Rules of Professional Conduct — Trust Accounting**
- Source: Each US state bar association
- Relevance: IOLTA rules vary by state. Software must accommodate varying state requirements for trust reconciliation frequency, ledger format, and reporting. Multi-jurisdiction firms need configurable trust accounting rules.

**PACER (Public Access to Court Electronic Records) / CM/ECF**
- Source: US Courts
- Developer Resources: https://pacer.uscourts.gov/file-case/developer-resources
- PACER Authentication API: https://pacer.uscourts.gov/help/pacer/pacer-authentication-api-user-guide
- PACER Case Locator (PCL) API: https://pacer.uscourts.gov/help/pacer/pacer-case-locator-pcl-api-user-guide
- Architecture: REST API; supports XML and JSON; token-based authentication (not OAuth)
- Relevance: Federal court e-filing system. Practice management platforms integrating court deadlines and filings must interact with PACER to retrieve docket entries and filing deadlines.

**ABA Formal Opinions on Technology Competence and Cybersecurity**
- Source: American Bar Association
- URL: https://www.americanbar.org/groups/cybersecurity/
- Relevance: ABA Comment 8 (technology competence) is now enforceable in 42 states as of 2026. Practice management software must support the security controls (MFA, encryption at rest/transit, audit logging, incident response) required for attorneys to satisfy their ethical obligations. ABA cybersecurity guidelines are non-binding but widely referenced by state bars.

---

### ISO Standards

**ISO/IEC 27001 — Information Security Management Systems (ISMS)**
- Official URL: https://www.iso.org/standard/27001
- Relevance: The gold standard for information security certification. Law firms and their software vendors are increasingly required by corporate clients to hold ISO 27001 certification as a prerequisite for RFP participation. A practice management platform must meet or facilitate compliance with ISO 27001 controls covering access management, encryption, incident response, and audit logging.

**ISO/IEC 27701:2025 — Privacy Information Management Systems (PIMS)**
- Official URL: https://www.iso.org/standard/27701
- Relevance: Extension of ISO 27001 covering privacy management; directly maps to GDPR and CCPA requirements. Law firms handle sensitive personally identifiable information (PII) and privileged matter data; the platform must support data subject rights, retention policies, and processing records required by ISO 27701.

**ISO 9001 — Quality Management Systems**
- Official URL: https://www.iso.org/standard/62085.html
- Relevance: Increasingly adopted by law firms as a quality assurance framework; practice management software that supports defined workflows, audit trails, and process documentation aids firms in achieving ISO 9001 certification.

**ISO 22301 — Business Continuity Management**
- Official URL: https://www.iso.org/standard/75106.html
- Relevance: Law firms require continuity guarantees for access to matter data; practice management platforms must demonstrate recovery time objectives, data backup, and failover capabilities consistent with ISO 22301.

---

### W3C & IETF Standards

**RFC 9110 — HTTP Semantics**
- Official URL: https://www.rfc-editor.org/rfc/rfc9110
- Relevance: Foundational standard for RESTful API design; all reviewed platforms expose REST APIs governed by HTTP semantics.

**RFC 9457 — Problem Details for HTTP APIs**
- Official URL: https://www.rfc-editor.org/rfc/rfc9457
- Relevance: Standard format for structured error responses in REST APIs; recommended for the platform's developer-facing API to provide consistent, machine-readable error information.

**RFC 8288 — Web Linking**
- Official URL: https://www.rfc-editor.org/rfc/rfc8288
- Relevance: Governs hypermedia link relations used in REST API responses (e.g., pagination `Link` headers); relevant to API design for resources such as matter lists, invoice collections, and document repositories.

**RFC 7519 — JSON Web Tokens (JWT)**
- Official URL: https://www.rfc-editor.org/rfc/rfc7519
- Relevance: JWTs are commonly used as bearer tokens in OAuth 2.0 flows implemented by Clio, Smokeball, PracticePanther, and Rocket Matter APIs.

---

### Data Model & API Specifications

**OpenAPI Specification 3.1**
- Official URL: https://spec.openapis.org/oas/v3.1.0
- Relevance: Industry standard for documenting REST APIs. Clio and Rocket Matter expose OpenAPI-compatible API documentation. An AI-native practice management platform should publish a machine-readable OpenAPI 3.1 spec to support third-party integrations, SDK generation, and LLM tool calling.

**JSON Schema (draft-07 / 2020-12)**
- Official URL: https://json-schema.org/
- Relevance: Used to validate request and response payloads in REST APIs. All reviewed platforms use JSON as their primary data exchange format; JSON Schema enables strict validation of matter, contact, billing, and trust accounting data models.

**ISO 4217 — Currency Codes**
- Official URL: https://www.iso.org/standard/64758.html
- Relevance: PracticePanther API explicitly uses ISO 4217 currency codes in all billing-related API responses. Any practice management API handling billing amounts should standardise on ISO 4217.

**ISO 8601 — Date and Time Format**
- Official URL: https://www.iso.org/standard/70907.html
- Relevance: PracticePanther API uses UTC for all date objects; ISO 8601 is the standard for expressing court deadlines, billing dates, and time entries consistently across time zones.

---

### Security & Authentication Standards

**OAuth 2.0 (RFC 6749)**
- Official URL: https://www.rfc-editor.org/rfc/rfc6749
- Relevance: The authentication standard used by all major practice management platforms (Clio, Smokeball, PracticePanther, MyCase, Rocket Matter) for third-party API access. Both authorisation code flow (user-delegated) and client credentials flow (server-to-server) are supported across the market.

**OpenID Connect 1.0 (OIDC)**
- Official URL: https://openid.net/connect/
- Relevance: Identity layer built on OAuth 2.0; used for single sign-on (SSO) integrations with Microsoft Entra ID and Google Workspace, which law firms increasingly mandate.

**SOC 2 Type II**
- Source: AICPA
- URL: https://www.aicpa-cima.com/topic/audit-assurance/audit-and-assurance-tools-and-guidance/soc-2
- Relevance: Rocket Matter achieved SOC 2 certification in 2026; Clio and Smokeball also hold SOC 2. Corporate and insurance clients increasingly require SOC 2 attestation from law firm vendors. A practice management platform must demonstrate SOC 2 compliance to compete in the enterprise segment.

**NIST Cybersecurity Framework (CSF) 2.0**
- Official URL: https://www.nist.gov/cyberframework
- Relevance: The ABA and many state bars reference NIST CSF when advising on reasonable cybersecurity safeguards. Practice management platforms should map their security controls to NIST CSF functions (Identify, Protect, Detect, Respond, Recover).

**GDPR (Regulation (EU) 2016/679)**
- Official URL: https://gdpr.eu/
- Relevance: Applies to any platform processing personal data of EU-based clients or parties. UK GDPR applies post-Brexit. Law firms in the EU/UK must store client data in GDPR-compliant infrastructure. The platform must support data subject rights (access, deletion, portability) and data processing agreements.

**CCPA / CPRA (California Consumer Privacy Act / Privacy Rights Act)**
- Official URL: https://oag.ca.gov/privacy/ccpa
- Relevance: Applies to platforms serving California-based law firms or their clients. Requires disclosure of data collection practices and support for consumer rights requests.

---

### MCP Server Specifications

**Model Context Protocol (MCP)**
- Official URL: https://modelcontextprotocol.io/
- Relevance: The emerging standard for exposing structured context to AI assistants (Claude, GPT-4, etc.). A legal practice management platform with an MCP server would allow AI assistants to query matter data, retrieve billing records, look up contacts, and create time entries via natural language without custom API integration. This is a high-value AI-native differentiation opportunity. The `legal-mcp` project on Glama (https://glama.ai/mcp/servers/jscottym/legal-mcp) demonstrates early-stage community interest in legal MCP servers.

---

## Similar Products — Developer Documentation & APIs

### Clio
- **Description:** Market-leading cloud legal practice management platform. Manages matters, billing, documents, and client communication for small to mid-size firms.
- **API Documentation:** https://docs.developers.clio.com/
- **API Reference:** https://docs.developers.clio.com/api-reference/
- **Developer Hub:** https://www.clio.com/partnerships/developers/
- **GitHub Example App:** https://github.com/clio/example-third-party-application
- **Standards:** REST/JSON, OAuth 2.0, API v4
- **Authentication:** OAuth 2.0 (authorisation code flow)
- **Notes:** Two separate API surfaces — Clio Manage API and Clio Platform (Clio Grow) API. Active developer Slack community. No official SDK published; community SDKs available.

### Smokeball
- **Description:** AI-powered legal practice management with automatic time capture and a large jurisdiction-specific form library. Deeply integrated with Microsoft Word and Outlook.
- **API Documentation:** https://docs.smokeball.com/docs/api-docs/1e13a13124aee-introduction
- **GitHub (API Docs):** https://github.com/smokeballdev/api-docs
- **Standards:** REST/JSON, OAuth 2.0
- **Authentication:** OAuth 2.0 (client credentials and authorisation code flows)
- **Notes:** Partner-gated — API access requires a partnership agreement with Smokeball. Covers matter data, contacts, documents, time and billing, trust accounting, and client communications.

### MyCase
- **Description:** All-in-one legal practice management with a strong client portal, integrated trust accounting, and AI document automation.
- **API Documentation:** https://mycaseapi.stoplight.io/
- **Getting Started:** https://mycaseapi.stoplight.io/docs/mycase-api-documentation/k5xpc4jyhkom7-getting-started
- **Standards:** REST/JSON, OpenAPI
- **Authentication:** OAuth 2.0
- **Notes:** Public API launched November 2023. Supports read/write access to matters, contacts, documents, and billing. Webhook support for event-driven integration.

### PracticePanther
- **Description:** Intuitive matter management and billing platform popular with solo practitioners and small firms. PantherAccounting Plus (2026) adds native trust and operating accounting.
- **API Documentation:** https://support.practicepanther.com/en/articles/479897-practicepanther-api
- **API Access Request:** https://support.practicepanther.com/en/articles/480086-api-access
- **Standards:** REST/JSON, OData queries, ISO 4217 currency, UTC dates
- **Authentication:** OAuth 2.0
- **Notes:** Requires API access application approval. Supports OData query syntax for flexible data retrieval.

### Rocket Matter
- **Description:** Legal practice management with industry-leading time and billing, Kanban matter pipeline, and a major 2026 platform update (NextGen) with QuickBooks Online integration.
- **API Documentation:** https://developer.rocketmatter.com/
- **Standards:** REST/JSON, OAuth 2.0
- **Authentication:** OAuth 2.0
- **Notes:** SOC 2 certified. API covers time entries, contacts, matters, and documents.

### Actionstep
- **Description:** Workflow-centric legal practice management for mid-size and enterprise firms; highly configurable process automation across all matter types.
- **API Documentation:** https://www.actionstep.com/ (limited public documentation; available to partners)
- **Standards:** REST/JSON
- **Authentication:** OAuth 2.0
- **Notes:** Integration ecosystem includes Xero, QuickBooks Online, Google Workspace, and Microsoft 365. Webhook support for workflow event triggers.

### PACER / CourtDrive
- **Description:** PACER is the US federal court electronic records and filing system. CourtDrive provides a developer-friendly API layer over PACER data.
- **PACER Developer Resources:** https://pacer.uscourts.gov/file-case/developer-resources
- **PACER Authentication API:** https://pacer.uscourts.gov/help/pacer/pacer-authentication-api-user-guide
- **PACER Case Locator API:** https://pacer.uscourts.gov/help/pacer/pacer-case-locator-pcl-api-user-guide
- **CourtDrive:** https://www.courtdrive.com/
- **Standards:** REST/JSON and XML, token-based authentication (not OAuth)
- **Notes:** Practice management platforms integrating court deadline calendaring should integrate with PACER for federal court data. State court eCourt portals vary by jurisdiction.

### LawPay (AffiniPay)
- **Description:** The dominant legal payment processing platform, integrated with virtually every major practice management product as the default payment processor.
- **Developer Documentation:** https://developers.lawpay.com/ (AffiniPay developer portal)
- **Standards:** REST/JSON, OAuth 2.0, PCI-DSS Level 1
- **Authentication:** OAuth 2.0 / API Key
- **Notes:** Any practice management platform offering online payment collection must integrate with LawPay (and ideally Stripe) to meet attorney PCI compliance requirements. LawPay's compliance model is specifically designed for IOLTA trust payment processing.

---

## Notes

- The **LEDES API v2** (JSON-based) is an emerging replacement for the legacy pipe-delimited LEDES 1998B format. The LEDES Oversight Committee is actively soliciting public feedback on revised standards (https://ledes.org/ledes-new-proposed-revisions-standards-public-feedback-requested/). Early support for LEDES API v2 would differentiate an AI-native platform from incumbents still tied to legacy file formats.
- **MCP integration** is an emerging opportunity with no incumbent in the legal practice management space yet. An MCP server exposing matter, billing, and contact data would enable attorneys to interact with their practice management data via AI assistants, creating a strong AI-native differentiator.
- **State court eCourt APIs** are highly fragmented — there is no federal standard outside PACER. This is a significant gap in the competitive landscape, as most platforms rely on attorneys manually entering court deadlines rather than parsing them from official court data feeds.
- **LeanLaw** (https://www.leanlaw.co/) is a notable additional platform in the mid-market, positioned as a real-time QuickBooks integration layer providing IOLTA-compliant trust accounting across all 50 states. It demonstrates that QuickBooks-native approaches remain viable for firms with existing QuickBooks infrastructure.
