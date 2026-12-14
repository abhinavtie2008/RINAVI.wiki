# Data Lifecycle & User Rights

## Overview

RINAVI is designed to give citizens control over the information and documents they use during government-service application preparation.

This page explains the lifecycle of user information within RINAVI, including consent, storage, document processing, correction, deletion, retention and data export.

The objective is to make data handling understandable and ensure that users know what actions they can take.

## Data Lifecycle

Information within RINAVI generally follows these stages:

1. **Collection:** A user provides information or uploads a document for a specific task.
2. **Processing:** RINAVI processes supported documents using its deterministic extraction pipeline.
3. **Review:** Extracted information is presented for user confirmation, correction or rejection.
4. **Preparation:** Confirmed information may be used to prepare an application draft or supporting packet.
5. **Tracking:** Users may maintain application-related case records where the relevant consent is active.
6. **Deletion and retention:** Users can delete supported records, while applicable retention and audit rules govern remaining system records.

Information should only be processed for the purposes permitted by the user's active consent.

## Consent and Its Purposes

RINAVI separates consent into specific purposes rather than treating consent as one unrestricted permission.

The current consent purposes are:

- **Document Processing (`documents.processing`):** Allows RINAVI to process uploaded documents.
- **Profile Storage (`profile.storage`):** Allows confirmed information to be stored in the user's profile.
- **Application Preparation (`applications.preparation`):** Allows information to be used for preparing application drafts and related materials.
- **Case Tracking (`locker.tracking`):** Allows the relevant application case information to be maintained.

Users should be able to understand why each permission is needed and what functionality depends on it.

## Withdrawing Consent

Users can withdraw consent for an individual purpose.

When consent is withdrawn:

- New operations requiring that purpose must be blocked.
- Existing information is not automatically erased merely because consent was withdrawn.
- Other operations may remain available when their own consent requirements are satisfied.
- Users retain the ability to access applicable deletion controls.

Consent withdrawal and data deletion are separate actions.

Withdrawing a permission should never be presented as equivalent to deleting all previously stored information.

## Reviewing and Correcting Information

RINAVI should keep citizens involved in the handling of extracted information.

Users can review information extracted from their documents and, where supported:

- Confirm extracted values.
- Correct inaccurate information.
- Reject values that should not be used.
- Review source information and extraction confidence where available.
- Remove supported profile values and application records.

Deterministic extraction does not establish that information is accurate. Citizens remain responsible for reviewing their information before using it.

## Document and Profile Deletion

RINAVI provides deletion controls for supported records.

Depending on the record type, users can delete individual entries or use account-level deletion.

Deletion should be handled through the application's authorized operations and should respect user ownership boundaries.

Deleting a source document may also affect information derived from it, including associated extracted values.

Users should not assume that withdrawing consent automatically deletes documents, drafts or profile information.

## Account Deletion

RINAVI provides an account-deletion workflow intended to remove the user's account and associated application data.

The current deletion implementation covers documents, profile information, drafts and cases, and terminates the user's session.

Certain audit records may remain after account deletion to preserve the system's security and accountability trail. Their retained content is subject to the application's redaction controls.

Account deletion must not be described as guaranteeing the immediate removal of every record from every backup or operational system.

## Data Export

RINAVI provides an account export function so users can obtain a copy of their account information.

**Current limitation:** The implemented export contains user and consent records. It does not yet include document metadata, uploaded files or profile values.

Therefore, the current export should not be described as a complete portability solution or as a full download of everything stored by RINAVI.

Expanding export coverage requires additional implementation and verification.

## Retention and Cleanup

RINAVI includes a retention mechanism for cleaning up eligible records, expired sessions, unused invitations and orphaned files.

The retention operation is currently executed manually by an operator rather than through an automatically scheduled process.

Retention and deletion procedures must account for applicable database records, document files, exported copies and operational records.

Audit records may have different retention requirements from ordinary user data.

## Storage and Protection

RINAVI applies security controls to protect stored information.

The current implementation includes:

- User ownership and access-control checks.
- Purpose-specific consent enforcement.
- Redaction of restricted values in supported processing paths.
- AES-GCM encryption for document blobs when an encryption key is configured.
- Audit-event redaction and restricted detail-key controls.
- Account and record deletion mechanisms.

These protections should not be interpreted as meaning that every storage layer is always encrypted. The application database is not encrypted at rest by the application itself, and document encryption depends on the configured environment.

The storage configuration must be evaluated before any real-data or hosted deployment.

## User Responsibilities

Users should:

- Upload only documents needed for the task being performed.
- Review extracted information carefully.
- Confirm that information used in application drafts is accurate.
- Understand the purpose of each consent permission.
- Withdraw permissions when they are no longer needed.
- Use deletion controls when they want supported information removed.
- Review the scope and limitations of available exports.

RINAVI assists with preparation but does not take responsibility for the truthfulness of information submitted by the citizen.

## Current Implementation Status

The current V1 implementation supports purpose-specific consent, document processing, profile management, application preparation, case tracking, account deletion and a limited account export.

Important limitations remain:

- Account export is not yet complete.
- Retention cleanup is operator-run rather than scheduled.
- Audit records may remain after account deletion.
- Database encryption at rest is not provided by the application.
- Real citizen documents remain outside the currently assessed Phase A scope.

These limitations must be considered before expanding RINAVI to hosted environments or real citizen data.

## Guiding Principle

**Citizens should understand what information RINAVI uses, why it uses it, how they can control it and what happens when they decide to withdraw consent or delete their information.**