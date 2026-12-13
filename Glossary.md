# Glossary

This page explains the terminology used throughout RINAVI's product, architecture, development, and documentation.

It is intended to help citizens, contributors, reviewers, and developers understand the language used across the project.

## 1. Product and Application Terms

**RINAVI**

An independent, Assist-only application designed to help citizens understand requirements, organize documents, and prepare applications for government services. RINAVI does not submit applications or act on behalf of a government authority.

**Assist-only**

The operating principle that RINAVI helps citizens prepare applications while leaving review and official submission under the citizen's control.

**Citizen**

The individual using RINAVI to organize documents, review information, and prepare an application.

**Service Catalog**

The collection of supported government-service definitions maintained by RINAVI. Each service definition contains requirements, guidance, evidence checklists, and form templates.

**Service Pack**

A versioned definition of a particular government service. It describes the information and supporting evidence needed to prepare an application.

**Evidence**

A document or supporting item used to substantiate information required by a service.

**Evidence Group**

A logical grouping of documents required by a service pack, such as identity, residence, or income evidence.

**Application Draft**

A working version of an application prepared using confirmed profile values and information from the selected service pack.

**Preflight Validation**

The process of checking an application draft against its service-pack requirements before the citizen prepares the final packet. Missing or unresolved evidence is identified rather than silently assumed to exist.

**Assist Packet**

A copy-ready representation of the prepared application and its supporting information. It is intended to help the citizen complete the official process independently. It is not an application submission.

**Application Locker**

The area of RINAVI used to preserve completed application packets and track their journey using citizen-provided notes, reference numbers, acknowledgements, and status information.

**Application Case**

A record created from a completed application packet. It preserves a snapshot of the packet and allows the citizen to maintain their own application-tracking information.

## 2. Documents and Profile Terms

**Document Vault**

RINAVI's document-management area. It handles uploaded files, their processing status, and their storage and deletion.

**Document Processing**

The pipeline that reads supported documents, extracts available text, identifies supported fields, and records information needed for citizen review.

**Deterministic Extraction**

A rule-based extraction process in which the same input and rules produce predictable results. RINAVI's current extraction pipeline does not rely on an LLM or external AI inference service.

**Extracted Field**

A piece of information identified in a processed document, such as a name, address, or income value.

**Confidence Score**

An indication of how confidently the extraction pipeline identified a value. It is not proof that the value is correct.

**Source Locator**

Information identifying where an extracted value came from in its original document. A line locator, for example, can point the citizen towards the relevant line for verification.

**Profile Value**

A piece of citizen information maintained in the profile after it has been extracted or entered and reviewed.

**Promotion**

The process of moving an eligible extracted value from a processed document into the citizen's profile for review.

**Confirmation**

The citizen's action of accepting a reviewed profile value as correct.

**Correction**

The citizen's action of changing an extracted or existing profile value when it is inaccurate or incomplete.

**Stale Value**

A profile value whose original source document has been deleted or is no longer available as its source. A stale value should not be treated as a currently verified value.

**OCR (Optical Character Recognition)**

Technology used to extract text from images or scanned documents. OCR is not configured in the current RINAVI document-processing workflow; image uploads remain in `needs_attention`.

## 3. Consent, Privacy, and Security Terms

**Purpose-Specific Consent**

Permission granted by the citizen for a defined data-processing purpose. RINAVI checks the relevant active permission before allowing protected operations.

The four consent purposes currently recognized by the application are:

- `documents.processing` — permission for document processing.
- `profile.storage` — permission for profile-value storage.
- `applications.preparation` — permission for application preparation.
- `locker.tracking` — permission for application tracking.

**Consent Withdrawal**

The citizen's action of withdrawing a previously granted permission. New operations requiring that permission must stop. Withdrawal does not automatically erase existing data.

**Deny-by-Default**

A security principle under which access to a protected operation is denied unless the required permission has been granted and is active.

**Data Erasure**

The deletion of stored information, such as documents, profile values, or an account. RINAVI is designed to preserve deletion capabilities even after consent is withdrawn.

**Redacted Audit Trail**

A record of important application and account events that excludes document contents and personal document values.

**PII (Personally Identifiable Information)**

Information that identifies an individual or can be used to identify them, directly or indirectly. Examples include names, contact details, and government identification information.

**Aadhaar**

India's unique identification number issued by UIDAI. RINAVI's current design prevents the Aadhaar number itself from being promoted into profile values, drafts, exports, or prepared packets.

**Synthetic Data**

Artificially created information that does not represent a real person's personal records. RINAVI uses synthetic data for development and testing.

**Passkey**

A passwordless authentication credential based on public-key cryptography. RINAVI uses WebAuthn passkeys for authentication.

**AES-GCM**

An authenticated encryption algorithm used to encrypt document blobs when the required storage key is configured.

**Retention Runner**

An operator-invoked maintenance process that cleans up eligible expired sessions, unused invites, and orphaned document files. It is not a scheduled background service in the current implementation.

## 4. Architecture and Development Terms

**Modular Monolith**

An application architecture in which multiple clearly separated domain modules operate within a single deployable backend application. RINAVI uses this architecture with FastAPI.

**Domain Module**

A self-contained area of the backend responsible for a specific responsibility, such as identity, consent, documents, or applications.

**API (Application Programming Interface)**

A defined interface through which software components communicate. RINAVI's frontend communicates with its backend using API endpoints.

**Backend**

The server-side part of RINAVI, built with Python and FastAPI. It handles application logic, data processing, authentication, and storage operations.

**Frontend**

The user-facing part of RINAVI, built with Next.js, React, and TypeScript.

**Database Migration**

A version-controlled change to the database schema. RINAVI uses Alembic to manage migrations.

**CI (Continuous Integration)**

Automated checks that run against code changes to verify quality, correctness, and project requirements.

**ADR (Architecture Decision Record)**

A document that records an important architectural decision, why it was made, and its consequences. RINAVI stores these records under `docs/architecture/decisions/`.

**Definition of Done**

The checklist that determines whether a code change is sufficiently implemented, tested, documented, and reviewed to be considered ready for merging.

**LLM (Large Language Model)**

An AI model trained to understand and generate language. RINAVI's current document-extraction pipeline does not depend on an LLM.

## 5. Portal Access and Product Boundaries

RINAVI uses access levels to distinguish citizen-controlled activity from software interaction with government portals.

**A0 — No Portal Access**

RINAVI has no network connection to the government portal, does not store portal credentials, and does not maintain a portal session.

**A1 — Citizen-Driven Copy**

RINAVI prepares information that the citizen can copy or retype into the official portal using their own browser session. This is the current product's highest level of interaction.

**A2 — Assisted Fill**

A proposed future capability in which a browser extension or adapter helps populate fields in a citizen's already-authenticated portal session. It is not currently built and requires the necessary permission, legal assessment, and security review.

**A3 — Automated Submission**

Software-controlled portal login and application submission. This is outside RINAVI V1's scope and would require a new architectural decision and written authorization from the relevant portal operator.

**Official Portal**

The government-operated website or platform through which a citizen accesses a government service and completes the official application process.

**Portal Permission Register**

The project document that records portal access levels, known restrictions, permission requirements, and conditions that must be satisfied before any future portal integration is considered.

## 6. Project Status and Roadmap Terms

RINAVI uses four status labels to describe its capabilities.

**Built**

A capability that has been merged, tested in CI, and behaves as described.

**Partial**

A capability for which some implementation exists, but specific work or verification remains outstanding.

**Planned**

A future product direction or feature that is not implemented. A planned capability must never be described as available functionality.

**Deferred**

A capability deliberately excluded from the current scope. It may be reconsidered when a documented condition or requirement changes.

### Planned Product Tracks

The following names appear in RINAVI's roadmap. They represent future directions, not currently available application modules.

**Companion**

A planned browser extension intended to guide citizens through government portals and potentially support permission-controlled assisted filling.

**Resolve**

A planned advisory capability for understanding application errors, rejections, and grievance-related recovery paths.

**Intelligence Engine**

A proposed service-knowledge capability intended to strengthen how RINAVI organizes government-service requirements, sources, and validation rules.

**Professional**

A planned multi-client workspace direction for professionals or organizations assisting citizens with application preparation.

**ReadyQueue**

A planned appointment-readiness direction intended to help citizens prepare for appointment-based processes.

**Compliance Resolver**

A proposed read-only capability that could provide advisory readiness information based on available application and evidence data. It would not replace the official portal's eligibility decision.

## 7. Pilot and Demonstration Terms

**Phase A**

The initial controlled, synthetic-data usability and trust-study phase described in RINAVI's pilot documentation. It is distinct from a public product launch or a real-document pilot.

**Local Demo**

The Docker-based demonstration environment that runs RINAVI's application stack locally using PostgreSQL. It is intended for synthetic data and development, not as a production deployment.

**Static Demo**

A separate browser-only demonstration located under the repository's `docs/` directory. It has no application backend and stores entered information in the visitor's browser storage. It is not the production web application.

**Pilot Readiness Gate**

A condition or verification requirement that must be satisfied before a particular pilot activity or deployment can proceed.

**Legal and Privacy Review**

The independent review of RINAVI's data practices, privacy documentation, legal obligations, user notices, consent, and product boundaries. A positive review does not automatically clear every other pilot or deployment gate.

## 8. Abbreviations

- **ADR** — Architecture Decision Record.
- **API** — Application Programming Interface.
- **CI** — Continuous Integration.
- **DPDP** — Digital Personal Data Protection.
- **LLM** — Large Language Model.
- **OCR** — Optical Character Recognition.
- **PII** — Personally Identifiable Information.
- **UIDAI** — Unique Identification Authority of India.
- **V1** — Version 1 of the RINAVI product.

## 9. Related Documentation

For more context about the terminology used in RINAVI, refer to:

- [System Architecture](https://github.com/abhinavtie2008/RINAVI/wiki/System-Architecture)
- [Developer Guide](https://github.com/abhinavtie2008/RINAVI/wiki/Developer-Guide)
- [Module Registry](https://github.com/abhinavtie2008/RINAVI/blob/main/docs/product/modules.md)
- [Feature Status](https://github.com/abhinavtie2008/RINAVI/blob/main/docs/product/feature-status.md)
- [Data Map](https://github.com/abhinavtie2008/RINAVI/blob/main/docs/compliance/data-map.md)
- [Portal Permission Register](https://github.com/abhinavtie2008/RINAVI/blob/main/docs/compliance/portal-permission-register.md)

**Important:** When a term's meaning changes in the implementation, update this glossary and the relevant authoritative technical documentation together.