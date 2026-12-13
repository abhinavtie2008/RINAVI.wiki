# RINAVI — Product Modules

### One connected ecosystem for citizen-service assistance.

RINAVI is envisioned as a modular citizen-services ecosystem designed to simplify the way individuals discover, understand, prepare, navigate and manage administrative services.

Rather than building a collection of disconnected tools, RINAVI aims to create a connected platform in which each module addresses a specific part of the citizen's administrative journey.

The ecosystem is organised around one core platform, supported by shared intelligence and several specialised products.

> **Development status matters:** This page documents both the current implementation and the long-term product vision. A planned module or capability is not necessarily implemented or available.

---

## 1. RINAVI Portal — Core Citizen Platform

**Status: V1 implemented; hardening and readiness work ongoing.**

RINAVI Portal is the foundation of the ecosystem. It provides the core environment through which citizens can organise their information, understand service requirements and prepare application-related documents.

The current V1 is deliberately limited to an assist-only workflow.

### Core capabilities

**Identity and Access**

- Citizen authentication and session management.
- Passkey-based authentication support.
- Secure session handling.
- Invite-only pilot access mechanisms.

**Consent and Permissions**

- Purpose-specific consent mechanisms.
- Consent granting, withdrawal and regranting.
- Purpose-based API access enforcement.
- Audit records for relevant actions.

**Document Management**

- PDF and TXT document upload.
- Deterministic document extraction.
- Document classification.
- Extraction of supported information fields.
- Confidence indicators and source-line references.
- User review and correction of extracted information.
- Tracking of stale information when source documents are removed.

**Citizen Profile**

- Reusable citizen information.
- User-confirmed profile values.
- Data provenance.
- Manual correction and freshness management.

**Service Catalogue**

- Versioned service information.
- Official-source-linked service metadata.
- Document requirements and checklists.
- Service-specific application preparation templates.

**Application Preparation**

- Draft creation and management.
- Population of draft fields using confirmed profile information.
- Deterministic validation.
- Missing-evidence identification.
- Review of prepared application information.
- Copy-ready application preparation packet generation.

**Application Locker and Audit**

- Organised application cases.
- User-entered reference numbers and notes.
- Case events and history.
- Reuse of previous evidence where appropriate.
- Audit logging.

### Current V1 scope

The current supported service workflow is:

**Delhi e-District — Income Certificate**

Delhi Domicile Certificate remains a potential future service pack rather than an active supported workflow.

### Current technical foundation

The V1 is built as a modular monolith with:

- Next.js frontend.
- FastAPI backend.
- SQLite local development database.
- PostgreSQL compatibility testing in CI.
- Docker-based development environment.
- Automated testing and browser-level verification.

The backend currently contains nine modules:

1.  Identity
2.  Consent
3.  Vault
4.  Documents
5.  Profile
6.  Catalog
7.  Applications
8.  Locker
9.  Audit

### Current boundaries

RINAVI Portal does not:

- Submit applications on behalf of citizens.
- Access or operate government portals.
- Store government portal passwords.
- Handle OTPs or CAPTCHAs.
- Claim government affiliation or endorsement.

The citizen remains responsible for reviewing and submitting their application through the appropriate official channel.

---

## 2. RINAVI Intelligence Engine

**Status: Future planned module.**

The Intelligence Engine is envisioned as the shared knowledge and reasoning foundation for the broader RINAVI ecosystem.

Its purpose is to give different RINAVI products access to consistent service knowledge, document understanding, requirement logic and workflow intelligence.

Instead of independently implementing these capabilities in every product, the Intelligence Engine would provide reusable services to the ecosystem.

### A. Government Service Knowledge System

- Structured knowledge of government services.
- Service requirements and eligibility information.
- Jurisdiction-aware service information.
- Department and service relationships.
- Official source registry.
- Source verification timestamps.
- Monitoring of relevant changes in service rules and notices.

### B. Document Intelligence

- OCR and scanned-document understanding.
- Document classification.
- Structured information extraction.
- Cross-document consistency checks.
- Document quality and readability assessment.
- Expiry and validity tracking.
- Information provenance and confidence tracking.

### C. Requirement and Eligibility Intelligence

- Service-specific requirement analysis.
- Missing-document identification.
- Prerequisite mapping.
- Field and document mapping.
- Format and consistency validation.
- Advisory eligibility guidance with clear uncertainty.

Eligibility guidance must remain advisory. RINAVI should not represent its interpretation as an official government eligibility decision.

### D. Workflow Intelligence

- Understanding the citizen's intended administrative task.
- Identifying the next relevant preparation step.
- Application requirement orchestration.
- Workflow state management.
- Error and interruption classification.
- Recovery guidance.
- Permission-aware workflow execution.

### E. Natural Language and Knowledge Access

- Natural-language service discovery.
- Plain-language explanations.
- Context-aware guidance.
- Retrieval-assisted answers grounded in verified sources.
- Multilingual service understanding.
- Government-service knowledge graph.

### Long-term objective

The Intelligence Engine should become a shared intelligence layer that powers RINAVI Portal, Companion, Resolve and other future products.

It is not intended to replace deterministic validation with unrestricted AI decisions. High-consequence checks should remain testable, transparent and rule-based wherever appropriate.

---

## 3. RINAVI Companion

**Status: Future planned module.**

RINAVI Companion is envisioned as a browser extension that assists citizens while they independently navigate supported government-service websites.

Its purpose is to reduce the confusion associated with complex portal interfaces by providing contextual explanations and user-controlled guidance.

### A. Portal Navigator

- Help users identify the appropriate official service.
- Guide users towards relevant portal pages.
- Explain the sequence of steps involved in an application.
- Display contextual instructions.

### B. Page Guide

- Recognise supported portal pages.
- Explain the purpose of individual form fields.
- Display visual highlights and contextual markers.
- Provide tooltips and step-by-step instructions.
- Explain common form errors.

### C. SmartFill

A future assisted-autofill capability that could use confirmed information from RINAVI to help populate supported form fields.

Planned safeguards include:

- User approval before autofilling.
- Source and confidence information for suggested values.
- Conflict detection.
- Field-by-field review.
- Undo and clear functionality.
- Explicit permission controls.

### D. Permission Control Centre

- Manage enabled portal permissions.
- Pause or disable assistance.
- Review supported portal access.
- Clear temporary assistance data.
- Control what information can be used for autofill.

### E. Desktop and Mobile Connection

A future companion experience could allow the citizen's phone to act as a control centre while using RINAVI Companion on a desktop browser.

Potential capabilities include:

- Secure phone-to-desktop pairing.
- Reviewing suggested information on a phone.
- Confirming autofill actions.
- Managing assistance permissions.
- Receiving relevant workflow notifications.

### Important integration boundary

Companion is not currently built.

Any future interaction with live government portals, including page recognition and autofill, will require appropriate portal-specific permission, legal assessment, technical security review and compatibility testing.

It must not capture passwords, OTPs or CAPTCHAs, or automatically submit applications.

---

## 4. RINAVI Resolve

**Status: Future planned module.**

RINAVI Resolve is envisioned as the problem-solving and application-recovery layer of the ecosystem.

While RINAVI Portal focuses on preparation and Companion focuses on navigation, Resolve focuses on helping citizens understand and recover from problems encountered during administrative workflows.

### A. Application Error Intelligence

- Interpret commonly encountered application errors.
- Explain technical messages in plain language.
- Identify possible causes.
- Suggest appropriate corrective steps.
- Distinguish confirmed information from possible explanations.

### B. Document Rejection Assistance

- Explain document rejection messages.
- Identify possible document deficiencies.
- Generate corrective checklists.
- Help organise replacement or supporting documents.
- Explain common formatting and readability problems.

### C. Interrupted Workflow Recovery

- Guide users after interrupted application sessions.
- Help reconstruct the state of a previously prepared application.
- Organise saved information and supporting evidence.
- Provide recovery instructions for incomplete workflows.

### D. Payment and Transaction Uncertainty

- Help organise payment references and receipts.
- Explain possible next steps when payment status is unclear.
- Help prepare evidence for contacting the appropriate support channel.

Resolve will not independently reverse transactions or claim that an uncertain payment has succeeded.

### E. Rejection, Correction and Grievance Guidance

- Explain rejection or objection notices.
- Identify relevant correction requirements.
- Organise supporting evidence.
- Help prepare grievance-related document packets.
- Explain possible official escalation channels.

### F. Application Record Intelligence

- Organise acknowledgements and receipts.
- Identify possible duplicate-submission situations.
- Maintain an application history.
- Help citizens track follow-up tasks and deadlines.

### Long-term objective

Resolve should make RINAVI useful beyond the initial preparation stage by helping citizens understand what to do when something goes wrong.

---

## 5. RINAVI Professional

**Status: Future planned module.**

RINAVI Professional is envisioned as a business-to-business platform for organisations and professionals who assist citizens with administrative processes.

Potential users include:

- Common Service Centres (CSCs).
- eMitra operators.
- Educational institutions.
- Universities and colleges.
- NGOs.
- Institutional helpdesks.
- Authorised service-assistance providers.

### A. Multi-client Case Management

- Manage multiple citizen cases.
- Organise documents and supporting information.
- Maintain individual case histories.
- Track application preparation progress.
- Assign cases to designated operators.

### B. Organisation Workspaces

- Separate institutional workspaces.
- Organisation-level administration.
- Role-based access.
- Operator management.
- Permission and activity tracking.
- Tenant isolation.

### C. Workflow and Queue Management

- Case assignment.
- Internal processing queues.
- Case status tracking.
- Deadline and follow-up management.
- Operator notes.
- Workload visibility.

### D. Citizen Consent and Transparency

- Record citizen permissions.
- Maintain access histories.
- Make operator activities auditable.
- Separate citizen data across cases and organisations.
- Provide controlled information sharing.

### E. Institutional Intelligence

- Organisation-level operational analytics.
- Case processing statistics.
- Common documentation issue patterns.
- Service workload insights.
- Workflow bottleneck identification.

Analytics must respect privacy, access permissions and data minimisation requirements.

### F. Partner Ecosystem

- Institutional onboarding.
- Partner management.
- Integration capabilities.
- Managed deployment possibilities.
- Organisation-level licensing.

### Potential business model

RINAVI Professional could eventually operate through subscription-based licensing, institutional plans, operator seats and managed deployments.

The objective is to provide organisations with a structured operational platform rather than merely another document-management tool.

---

## 6. RINAVI ReadyQueue

**Status: Future planned module.**

RINAVI ReadyQueue is envisioned as a specialised appointment-readiness and availability-coordination ecosystem, initially exploring visa appointment-related workflows.

The objective is to help applicants prepare for appointments, coordinate preferences and make better use of legitimately available appointment information.

### A. Applicant Readiness Profiles

- Applicant information and appointment requirements.
- Document readiness tracking.
- Travel and appointment deadline information.
- City and date preferences.
- Flexibility settings.

### B. Appointment Availability Intelligence

- Track authorised appointment availability information.
- Monitor official announcements and permitted notifications.
- Organise relevant appointment information.
- Identify availability patterns where reliable data is available.

### C. Intelligent Applicant Matching

- Match applicant preferences with legitimately available appointment opportunities.
- Consider preferred dates and locations.
- Support family and group appointment planning.
- Provide transparent matching criteria.
- Avoid opaque or preferential paid queue-jumping.

### D. Notifications and Coordination

- Notify applicants about relevant authorised availability information.
- Help coordinate appointment preparation.
- Maintain appointment-related records.
- Support deadline-aware planning.

### E. Institutional and Demand Intelligence

For authorised institutional partners, future capabilities could include:

- Appointment-demand analysis.
- Aggregated capacity-utilisation insights.
- Availability forecasting.
- Applicant readiness analytics.
- Institutional appointment coordination.

### Important operational boundary

ReadyQueue cannot create official appointment slots, manipulate booking systems, bypass queues or guarantee appointments.

Any automated access to appointment inventory or booking information would require explicit authorisation and appropriate integrations with the relevant providers.

---

## 7. Shared Capabilities Across the Ecosystem

The modules above are separate products, but many of their underlying capabilities should be shared.

The following are cross-platform capabilities rather than necessarily standalone products.

### A. Citizen Identity and Personal Information

- Citizen profiles.
- User-controlled information.
- Purpose-specific consent.
- Delegated family access in a future version.
- Controlled information sharing across modules.

### B. Document and Information Management

- Personal document organisation.
- Document classification.
- Extraction and provenance.
- Expiry and validity checks.
- Document packaging.
- Controlled sharing.
- Import from user-selected sources.

Official external document integrations, including DigiLocker, would require appropriate approval and integration arrangements.

### C. Service Knowledge and Discovery

- Search across supported services.
- Jurisdiction-aware service discovery.
- Service prerequisites.
- Official-source verification.
- Plain-language requirements.
- Service-change monitoring.

### D. Accessibility and Communication

- Multilingual support.
- Voice-guided assistance.
- Plain-language explanations.
- Screen-reader support.
- Low-bandwidth workflows.
- Accessible interface design.

### E. Notifications and Administration

- Application reminders.
- Document expiry notifications.
- Follow-up tasks.
- Appointment-related reminders.
- Personal administrative calendars.

### F. Security and Trust

- Purpose-specific consent.
- Data minimisation.
- Role-based access.
- Encryption and key management.
- Audit trails.
- Retention and deletion controls.
- Security monitoring.
- Incident response.
- Transparent source and information provenance.

These capabilities should be developed consistently rather than independently reinvented by each module.

---

## 8. How the Modules Connect

The long-term RINAVI ecosystem can be understood as a set of specialised products supported by shared capabilities.

| Layer | Responsibility |
|---|---|
| Citizen Platform | Core citizen experience through RINAVI Portal |
| Shared Intelligence | Service knowledge, document intelligence and workflow reasoning |
| Navigation Assistance | RINAVI Companion |
| Problem Resolution | RINAVI Resolve |
| Institutional Operations | RINAVI Professional |
| Appointment Coordination | RINAVI ReadyQueue |
| Shared Foundation | Identity, consent, documents, permissions, security and audit |

The intended relationship is:

- Portal provides the core citizen preparation experience.
- Intelligence Engine provides reusable service and document intelligence.
- Companion provides contextual browser-based assistance.
- Resolve helps citizens understand and recover from problems.
- Professional supports organisations assisting multiple citizens.
- ReadyQueue explores appointment-readiness and coordination workflows.

The modules may evolve independently, but their shared capabilities should follow consistent architecture, security and privacy principles.

---

## 9. Development Philosophy

RINAVI will be developed incrementally.

The long-term vision must not compromise the reliability of the current product.

The development approach follows these principles:

1.  Build and verify the core platform before expanding into additional product areas.
2.  Introduce new modules through clearly documented requirements and architectural decisions.
3.  Reuse shared capabilities wherever possible.
4.  Keep high-consequence validation transparent and testable.
5.  Preserve user control over important actions.
6.  Make external integrations dependent on appropriate permission and security reviews.
7.  Distinguish implemented capabilities from experiments, research and future proposals.
8.  Maintain evidence for testing, accessibility, privacy and operational readiness.

### Current Development Focus

The immediate priority remains completing the remaining V1 quality and readiness work.

Future module development should proceed through separate research, architecture and implementation stages.

The existence of a module in this roadmap does not mean it is currently available, authorised for deployment or ready for real citizen data.

---

### Building a Connected Citizen-Service Ecosystem

RINAVI's long-term ambition is to make administrative processes easier to understand, prepare for and manage.

Each module addresses a different part of that journey, while the broader ecosystem aims to provide a consistent, accessible and citizen-controlled experience.

**RINAVI Portal — Understand. Prepare. Navigate. Manage.**
