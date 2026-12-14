# Known Limitations & Unsupported Functionality

## Overview

RINAVI is an evolving citizen-services assistance platform. While its V1 foundation supports document processing and application preparation for a defined government service, several capabilities remain incomplete, unsupported or intentionally deferred.

This page documents the current limitations of the platform to maintain transparency and prevent users, contributors and reviewers from making assumptions about its capabilities.

## Document Processing Limitations

### Supported Formats

The current deterministic document-processing pipeline supports:

- PDF documents.
- TXT documents.

PNG and JPEG files may be accepted by the upload interface, but their contents cannot currently be extracted into usable application evidence.

### OCR Is Not Implemented

RINAVI does not currently provide Optical Character Recognition (OCR).

Image-based documents are marked for manual attention rather than being treated as successfully processed.

Users should provide supported documents containing readable text wherever possible.

No OCR provider or external AI-based document-processing service is currently part of V1.

## Service Coverage Limitations

RINAVI does not support every government service, department or application process.

The current published catalogue contains one service pack:

- Delhi Income Certificate.

The Delhi Domicile Certificate exists as a candidate pack but is not currently served by the application.

A service should not be considered supported merely because research has started or a candidate pack exists.

Additional services require independent research, evidence verification, validation and an explicit promotion decision.

## Language Limitations

The current application experience is English-only.

A Hindi comprehension layer is part of the future roadmap but has not yet been implemented.

Unreviewed translations must not be presented as official government instructions or used as a substitute for authoritative source material.

## Application Preparation Limitations

RINAVI assists with organizing information, reviewing extracted values and preparing application materials.

It does not:

- Submit applications to government portals.
- Access authenticated government portal sessions.
- Automatically fill or operate official government forms.
- Store government portal passwords.
- Handle OTPs or CAPTCHA challenges.
- Guarantee eligibility, approval or application outcomes.

The citizen remains responsible for reviewing the prepared information and submitting the application through the appropriate official channel.

Preparing an application packet does not mean that an application has been submitted.

## Data Export Limitations

The current account export contains user and consent records.

It does not yet provide a complete export of uploaded documents, document metadata or profile values.

Accordingly, the existing export functionality should not be described as a complete copy of all information stored by RINAVI.

## Storage and Retention Limitations

RINAVI includes encryption for document blobs when an encryption key is configured.

However, encryption is not uniform across every storage layer. The application database is not encrypted at rest by the application itself.

The ordinary development demo configuration also does not configure a document-storage encryption key.

The retention cleanup mechanism is currently operator-run manually rather than automatically scheduled.

These limitations must be addressed and independently evaluated before introducing real citizen documents or expanding deployment.

## Accessibility Limitations

RINAVI has automated accessibility checks, keyboard-navigation tests, responsive reflow checks, error-recovery tests and a manual NVDA assessment.

The VoiceOver assessment remains outstanding because macOS hardware is unavailable for the current evaluation.

Therefore, the existing test results must not be interpreted as proof of complete WCAG 2.2 AA conformance.

The detailed findings and documented exceptions are maintained in the Accessibility Audit.

## Deployment and Pilot Limitations

The ordinary local Compose configuration is intended for development and demonstration, not public deployment.

A separate pilot configuration has been prepared, but it is not deployed or authorized for general use.

The current Phase A legal-review scope is limited to local operation on an operator-controlled machine, adult supervised volunteers, synthetic SPECIMEN documents, English-only use and notes without audio, video or screen recording.

A positive assessment for this phase does not authorize hosted deployment, remote participant access or the processing of real citizen documents.

Those activities require separate reviews and readiness decisions.

## Deferred and Future Capabilities

The following capabilities are not part of the currently supported V1 product:

- **RINAVI Companion:** Planned browser extension for guided interaction with government portals.
- **RINAVI ReadyQueue:** Future direction for appointment and queue-related assistance.
- **Hindi comprehension layer:** Planned language-support capability.
- **Additional service packs:** Subject to independent research and approval.
- **OCR:** Subject to a separate technical, privacy and security assessment.
- **DigiLocker integration:** Requires appropriate partner permission and legal review.
- **Compliance Resolver:** A future read-only readiness capability.

These items represent future directions, not existing product functionality.

## Reporting Limitations and Improvements

Known limitations should be documented rather than concealed.

When a limitation is resolved:

1. Verify the implementation.
2. Add or update relevant tests.
3. Confirm that the change respects the product's security and privacy boundaries.
4. Update the feature-status documentation.
5. Update this page when the limitation is no longer applicable.

A proposed feature, open pull request or passing isolated test does not by itself establish that a capability is available to users.

## Guiding Principle

**RINAVI should be transparent about what it can do, honest about what it cannot do and careful not to promise capabilities that have not been implemented, verified or approved.**