# System Architecture

## 1. Overview

RINAVI uses a **modular monolith architecture** designed to keep the application maintainable, privacy-conscious, and extensible.

The system has three primary components:

- **Frontend:** Next.js application providing the citizen-facing interface.
- **Backend:** Python FastAPI application handling authentication, consent, documents, profiles, service packs, application preparation, and tracking.
- **Service Catalog:** Version-controlled service definitions containing requirements, evidence checklists, guidance, and form templates.

The frontend communicates with the backend through API endpoints. The backend coordinates the domain modules and interacts with the database and document storage.

## 2. High-Level Architecture

The following diagram illustrates RINAVI's main logical components and their interactions.

```mermaid
flowchart TD
    A["Citizen"] --> B["Next.js Web Application"]
    B --> C["FastAPI Backend"]

    C --> D["Identity & Consent"]
    C --> E["Document Vault & Processing"]
    C --> F["Profile Management"]
    C --> G["Service Catalog"]
    C --> H["Application Preparation"]
    C --> I["Application Locker"]
    C --> J["Audit Trail"]

    E --> K["Document Storage"]

    D --> L["Database"]
    E --> L
    F --> L
    H --> L
    I --> L
    J --> L

    M["Versioned Service Definitions"] --> G
    N["Retention Runner"] --> L
    N --> K
```

*Note: This is a logical architecture diagram, not a deployment topology.*

## 3. Technology Stack

- **Frontend:** Next.js, React, and TypeScript.
- **Backend:** Python and FastAPI.
- **Database:** SQLite for local development and PostgreSQL for the Docker demonstration.
- **Document processing:** Deterministic Python pipeline.
- **Document storage:** Local disk storage.
- **Database migrations:** Alembic.
- **Testing:** Pytest, Vitest, and related tooling.
- **Containerization:** Docker Compose.

## 4. Backend Architecture

RINAVI uses a modular monolith rather than independently deployed microservices. The backend is organized into domain modules, each responsible for a specific area of application functionality.

### 4.1 Core Domain Modules

**Identity (`identity`)**

Handles user identity, authentication, sessions, and passkeys.

**Consent (`consent`)**

Manages purpose-specific consent grants and withdrawals.

**Document Vault (`vault`)**

Handles document uploads, storage, retrieval, and deletion.

**Document Processing (`documents`)**

Processes uploaded documents, classifies them, and extracts supported fields.

**Profile (`profile`)**

Manages extracted profile values, including review, correction, confirmation, and deletion.

**Service Catalog (`catalog`)**

Loads and serves version-controlled government-service definitions.

**Applications (`applications`)**

Manages application drafts, evidence checks, validation, and preparation.

**Application Locker (`locker`)**

Stores completed packet records, reference numbers, and application journey notes.

**Audit (`audit`)**

Maintains redacted records of important account and application events.

A separate `retention` package provides maintenance and cleanup operations. It does not expose a citizen-facing API route; it is invoked through an operator-run script.

### 4.2 Modules Outside V1

Two architectural tracks are deliberately excluded from V1:

- `execution` — automated application submission.
- `integrations` — integrations with external government portals.

RINAVI V1 is **Assist-only**. These are planned architectural extensions, not implemented functionality.

## 5. Document Processing Pipeline

Document processing is designed to be deterministic and traceable.

The current workflow follows these steps:

1. The citizen uploads a supported document.
2. The backend validates the upload and records its metadata.
3. The processing pipeline extracts available text.
4. The pipeline identifies supported fields and assigns confidence information.
5. Extracted values retain source-location information, such as line locators.
6. The citizen reviews the extracted information before confirming or correcting profile values.

The current pipeline does not rely on an LLM or an external AI inference service.

**Current limitations:**
- PDF and TXT are the supported processing formats.
- PDFs are parsed in a separate, resource-limited child process with a hard timeout; parsing still happens during the upload request.
- A document's extracted fields are listed only while it has the `processed` status.
- Image uploads are accepted but remain in `needs_attention` because OCR is not configured.
- Extracted information is not automatically treated as verified citizen information.

## 6. Data and Storage Architecture

RINAVI separates structured application data from uploaded document bytes.

- **Database:** Stores account records, consent history, document metadata, extracted values, profile information, drafts, application cases, and audit events.
- **Document storage:** Stores uploaded document bytes separately from database records.
- **Service catalog:** Stores version-controlled service packs and templates in the repository.

### 6.1 Encryption

Document blobs use AES-GCM encryption when a storage key is configured. The production configuration requires that key.

The ordinary local Docker demonstration does not configure blob encryption by default.

The database itself is not encrypted at rest by the application. Deployment-level storage protection remains a separate responsibility.

## 7. Consent and Privacy Architecture

Consent is enforced through purpose-specific backend checks. A feature that requires consent must verify the relevant active consent before performing the protected operation.

The system is designed to preserve citizen control:

- Consent can be withdrawn.
- Withdrawal prevents new operations that require the withdrawn purpose.
- Document and account deletion remain available even after consent withdrawal.
- Audit events are redacted and do not store document contents or personal document values.

RINAVI does not use uploaded documents for external AI inference in the current implementation.

## 8. Application Preparation Flow

The application preparation process connects the document, profile, and service-catalog modules.

1. The citizen selects a supported service.
2. RINAVI loads the corresponding versioned service pack.
3. The citizen reviews information extracted from their documents.
4. Confirmed profile values can populate application drafts, subject to the required consent.
5. The system checks the draft against the service pack's requirements.
6. Missing evidence and unresolved fields are presented to the citizen.
7. The citizen can prepare and export a copy-ready Assist packet.
8. The citizen reviews the packet and submits the application independently through the official government process.

**RINAVI does not determine final eligibility or submit applications.** The official government portal remains authoritative.

## 9. Development and Deployment

### 9.1 Local Development

The local development environment uses:
- SQLite as the database.
- Next.js for the frontend.
- FastAPI for the backend.
- An explicitly enabled development sign-in route when using the provided development script.

### 9.2 Docker Demonstration

The repository includes a Docker Compose environment that runs the web application and backend with PostgreSQL.

This environment is intended for synthetic data and local development. It is not the same as the controlled pilot configuration.

### 9.3 Pilot Configuration

A separate production-posture Compose configuration exists for the pilot host. It uses stricter settings and required secrets.

It is not started by the ordinary local demo command. Refer to the pilot runbook and configuration checks before attempting any pilot deployment.

## 10. Architectural Principles

RINAVI follows seven core architectural principles:

1. **Assist-only by design:** The citizen remains responsible for official submission.
2. **Consent before processing:** Protected operations require the appropriate purpose-specific consent.
3. **Deterministic processing:** Current document extraction does not depend on LLM inference.
4. **Traceable information:** Extracted values retain source information for citizen review.
5. **Modular ownership:** Domain modules have clearly defined responsibilities.
6. **Privacy-conscious logging:** Personal document contents and PII should not enter audit logs.
7. **Explicit scope boundaries:** Planned features are never presented as implemented functionality.

## 11. Further Technical Documentation

For implementation-level details, refer to the following repository documents:

- [Architecture Decision Records](https://github.com/abhinavtie2008/RINAVI/tree/main/docs/architecture/decisions)
- [Module Registry](https://github.com/abhinavtie2008/RINAVI/blob/main/docs/product/modules.md)
- [Feature Status](https://github.com/abhinavtie2008/RINAVI/blob/main/docs/product/feature-status.md)
- [Data Map](https://github.com/abhinavtie2008/RINAVI/blob/main/docs/compliance/data-map.md)
- [Development Guide](https://github.com/abhinavtie2008/RINAVI/blob/main/CONTRIBUTING.md)

The repository's technical documentation and architecture decision records remain authoritative when implementation details change.