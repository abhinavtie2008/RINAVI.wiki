# Security & Privacy

## 1. Our Approach

Security and privacy are core principles of RINAVI's design, not optional additions.

RINAVI is designed around three fundamental ideas:

- **Citizen control:** Citizens review their information and remain responsible for official application submission.
- **Purpose-specific consent:** Protected operations require the appropriate active permission.
- **Data minimization:** The application should collect and retain only the information needed for its intended functionality.

RINAVI is an independent application and is not affiliated with or endorsed by any government authority.

## 2. What Information Does RINAVI Handle?

The current application handles several categories of information:

**Account Information**

- Account email and display name.
- Authentication and session-related records.
- WebAuthn passkey public-key credentials.

**Document Information**

- Uploaded document bytes.
- Document names, types, sizes, and processing status.
- Extracted fields, confidence information, and source locators.

**Profile Information**

- Citizen-provided or document-derived profile values.
- Corrections, confirmation status, and source information.

**Application Information**

- Application drafts and supporting-document references.
- Prepared application packets.
- Application reference numbers, acknowledgement numbers, and citizen-entered tracking notes.

**Consent and Audit Information**

- Consent purposes and their grant or withdrawal timestamps.
- Records of important account and application events.

For the detailed field-level inventory, see the [Data Map](https://github.com/abhinavtie2008/RINAVI/blob/main/docs/compliance/data-map.md).

## 3. Purpose-Specific Consent

RINAVI uses a deny-by-default consent model. Features that require access to citizen data must verify the relevant active permission before proceeding.

The application currently recognizes four consent purposes:

- `documents.processing` — Document processing and access.
- `profile.storage` — Profile-value storage and management.
- `applications.preparation` — Application drafting, validation, and preparation.
- `locker.tracking` — Application case and journey tracking.

Citizens can withdraw an active permission.

Two behaviours follow from this model:

- **Profile pre-fill:** New and refreshed application drafts take values from the profile only while `profile.storage` consent is active. Withdrawing it stops future pre-fill but does not erase values already in drafts.
- **Extracted fields:** A document's extracted fields are listed only while the document's status is `processed`. If a later retry fails, older values stay stored but are not offered until processing succeeds.

Withdrawal prevents new operations that require that permission. However, withdrawing consent does not automatically delete information already stored. Citizens retain separate deletion controls.

## 4. Document and Information Protection

### 4.1 Deterministic Processing

RINAVI's current document-extraction pipeline uses deterministic processing rules.

Uploaded documents are not sent to an external LLM or AI inference service for extraction.

Extracted information includes source-location information, such as line locators, to help citizens verify where a value came from.

Extraction confidence is an indication of the system's confidence, not proof that a value is correct.

### 4.2 Aadhaar Protection

RINAVI applies specific restrictions to Aadhaar information.

An identified Aadhaar-number field is stored as the literal marker `[REDACTED]` rather than the number itself. Aadhaar digits are prevented from entering profile values, application drafts, prepared packets, and exports.

The original uploaded document bytes can still contain the number until the document is deleted. This is one reason real-document processing requires additional security and privacy approval.

Database rows stored before this protection was added may still hold an Aadhaar-shaped number. A read-only scanner (`scripts/scan_restricted_values.py`) counts such values per table and column without printing them. It is meant to be run before any pilot, anything it flags needs a separate owner decision, and it can flag other twelve-digit numbers (false positives are expected). It does not read the stored document files, audit records, logs, backups or exports. Its execution against a pilot database is not yet recorded.

### 4.3 Storage Encryption

Document blobs support AES-GCM encryption when a storage encryption key is configured.

The production-posture pilot configuration requires a key file, but that configuration is not currently deployed.

**Important limitations:**

- The ordinary local Docker demonstration does not configure document-blob encryption by default.
- The application database is not encrypted at rest by the application itself.
- Encryption of document files should not be assumed unless the actual runtime configuration has been verified.
- Encryption-key protection and backup remain separate operational responsibilities.

RINAVI does not claim that every development or demonstration environment has complete encryption-at-rest protection.

### 4.4 PDF Parsing Limits

PDF text extraction runs in a separate child process with a scrubbed environment and a capped output size. The process is stopped hard after 30 seconds (a 20-second soft limit checked between pages, plus a 10-second grace period). It also has a memory limit (1,024 MB by default), a CPU limit, and a cap on concurrent parses (2 by default); the limits are configurable.

Parsing still happens while the upload request is open. There is no background job queue.

## 5. Authentication and Access Control

RINAVI supports WebAuthn passkeys for authentication.

Its authentication design includes:

- Public-key-based passkey authentication.
- Session-based access.
- Session revocation on sign-out.
- Ownership checks that restrict users to their own application records.
- Short-lived, single-use invitations for the controlled-pilot sign-in mode. The mode is built; verification of the participant flow on the actual pilot machine is still pending.

The server stores passkey public-key information rather than users' private passkey credentials.

There is no general-purpose staff or administrator account within the current V1 application.

Access to the underlying machine, database, and document-storage directory remains an important security boundary.

## 6. Logging and Audit Protection

RINAVI maintains an audit trail of important events, including authentication, consent changes, document activity, and application actions.

The audit system is designed to exclude:

- Uploaded document contents.
- Extracted personal field values.
- Aadhaar digits.
- Other personal details that should not appear in event records.

The application restricts which detail keys an audit event can record.

**An important retention detail:** Redacted audit records survive account deletion. They are retained as security records, with the account reference anonymized by setting the associated user reference to null.

Application logs and audit records are separate. Log retention depends on the deployment environment and has not been assigned a universal retention period.

## 7. Data Deletion and Retention

Citizens have deletion controls for documents, profile values, application drafts, application cases, and their account.

A key design principle is that deletion must remain available even after consent has been withdrawn.

The application supports:

- Individual document deletion.
- Individual and collection-level profile-value deletion.
- Individual and collection-level draft deletion.
- Individual and collection-level application-case deletion.
- Account deletion.

Deletion does not mean every related record disappears immediately. Redacted audit events remain, and data in backups follows its separate retention and close-out procedure.

RINAVI also includes an operator-run retention utility for eligible expired sessions, unused invitations, and orphaned document files.

**Current limitation:** Retention cleanup is not scheduled automatically. An operator must run the cleanup process. The retention policy also documents outstanding retention and backup decisions.

The current account export is partial: it includes the account record and consent history, but does not include documents or profile values.

Refer to the [Retention Policy](https://github.com/abhinavtie2008/RINAVI/blob/main/docs/compliance/retention-policy.md) for the detailed rules.

## 8. External Services and Government Portals

The current RINAVI application does not integrate with external AI inference services, analytics SDKs, advertising systems, or government-portal sessions.

It does not:

- Store government-portal passwords.
- Request or handle government OTPs.
- Solve or bypass CAPTCHAs.
- Scrape government portals.
- Submit applications on a citizen's behalf.
- Retrieve application status directly from a government portal.

The citizen independently accesses the official portal and completes the submission process.

### Static Demonstration

RINAVI also publishes a separate browser-only demonstration through GitHub Pages.

Information entered into that demonstration stays in the visitor's browser storage and is not sent to an application backend. GitHub, as the website host, may receive ordinary request metadata such as IP address, browser user agent, and requested path.

The static demonstration is intended for synthetic information only. It is not the actual RINAVI application.

## 9. Development and Pilot Data Boundaries

RINAVI follows a synthetic-data-only development policy.

Real identity documents, real Aadhaar numbers, portal credentials, OTPs, and other real personal information must never be placed in:

- Source code or test fixtures.
- Public GitHub issues or pull requests.
- Screenshots or demonstration material.
- CI logs or repository discussions.

The proposed Phase A controlled pilot also uses synthetic specimen documents and supervised adult participants.

Real-document processing, remote access, hosted deployment, and additional integrations require separate technical, legal, privacy, and security assessments.

A successful development test or synthetic pilot does not automatically authorize real-data use.

## 10. Security Limitations and Ongoing Improvements

RINAVI is under active development. Its security documentation records known limitations rather than presenting the application as completely secure.

Areas requiring continued attention include:

- Database encryption and stronger protection of stored data.
- Encryption-key custody and backup verification.
- Retention automation and audit-retention decisions.
- Running the restricted-values scan and deciding what to do with anything it flags.
- Moving PDF parsing out of the upload request into a background queue.
- Deployment and infrastructure security.
- Operational verification of backup, restoration, and session wiping.
- Security reviews before introducing new data processors or integrations.

The [Threat Model](https://github.com/abhinavtie2008/RINAVI/blob/main/docs/compliance/threat-model.md) documents identified threats, existing controls, and residual risks.

## 11. Reporting Security Vulnerabilities

Security vulnerabilities should be reported privately rather than through public GitHub issues.

To report a vulnerability:

1. Open the RINAVI repository on GitHub.
2. Navigate to the **Security** tab.
3. Select **Report a vulnerability** using GitHub's private vulnerability reporting feature.
4. Describe the affected area and provide reproduction steps using synthetic data.

Possible affected areas include the backend, web application, document storage, authentication, and audit system.

Do not include real citizen information, credentials, or private documents in a vulnerability report.

See the repository's [Security Policy](https://github.com/abhinavtie2008/RINAVI/blob/main/SECURITY.md) for the current reporting instructions.

## 12. Related Documentation

For more detailed information about RINAVI's security and privacy implementation, consult:

- [Security Policy](https://github.com/abhinavtie2008/RINAVI/blob/main/SECURITY.md)
- [Data Map](https://github.com/abhinavtie2008/RINAVI/blob/main/docs/compliance/data-map.md)
- [Threat Model](https://github.com/abhinavtie2008/RINAVI/blob/main/docs/compliance/threat-model.md)
- [Privacy Notice Draft](https://github.com/abhinavtie2008/RINAVI/blob/main/docs/compliance/privacy-notice-draft.md)
- [Retention Policy](https://github.com/abhinavtie2008/RINAVI/blob/main/docs/compliance/retention-policy.md)
- [Portal Permission Register](https://github.com/abhinavtie2008/RINAVI/blob/main/docs/compliance/portal-permission-register.md)
- [System Architecture](https://github.com/abhinavtie2008/RINAVI/wiki/System-Architecture)
- [Developer Guide](https://github.com/abhinavtie2008/RINAVI/wiki/Developer-Guide)

---

*RINAVI treats security and privacy as continuing responsibilities. Its safeguards, policies, and limitations should evolve alongside the application, and no security measure should be presented as a guarantee of complete protection.*