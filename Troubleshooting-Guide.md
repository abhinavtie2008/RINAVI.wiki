# Troubleshooting Guide

## Overview

This guide covers common issues that may occur while using RINAVI, particularly during document upload, extraction, profile review and application preparation.

It provides practical troubleshooting steps while explaining the limitations of the current V1 implementation.

## Document Upload Issues

### Unsupported File Format

**Problem:** A document cannot be processed because its format is unsupported.

**Possible cause:** The current extraction pipeline supports PDF and TXT documents. Image files do not currently have OCR support.

**What to do:**
- Check the document format.
- Use a supported PDF or TXT document.
- Avoid renaming an image file to make it appear to be a PDF.
- Do not assume that an accepted image upload means its contents were extracted.

### Document Upload Failed

**Problem:** A document could not be uploaded successfully.

**Possible causes:**
- Temporary network interruption.
- Backend service unavailable.
- File-size or upload validation restrictions.
- Authentication or permission issues.

**What to do:**
- Check the network connection.
- Verify that the file meets the application's upload restrictions.
- Retry the upload when the service is available.
- Check whether the document was already uploaded before retrying.

A failed upload must not be interpreted as a successful document submission.

### Document Requires Manual Attention

**Problem:** A document was uploaded but could not be processed into usable information.

**Possible causes:**
- Image-based content without OCR support.
- PDF without a readable text layer.
- Unsupported or malformed document content.
- Extraction failure or resource limits.

**What to do:**
- Review the document and confirm that it contains readable text.
- Use a supported document format.
- Upload a clearer text-based version where available.
- Review any information that RINAVI could not extract manually.

## Document Extraction Issues

### No Information Was Extracted

**Problem:** The document was processed but no useful fields were identified.

**Possible causes:**
- The document does not contain recognizable text.
- The text does not match the supported extraction patterns.
- The document contains information outside the current extraction scope.

**What to do:**
- Check the document's contents.
- Confirm that the document relates to the intended application.
- Review the extraction result and any attention notices.
- Correct or provide missing information through the supported application workflow.

RINAVI does not guarantee that every document will produce extractable fields.

### Extracted Information Appears Incorrect

**Problem:** A value extracted from a document does not match its original content.

**What to do:**
- Compare the extracted value with the source document.
- Review its source information and confidence where available.
- Correct or reject inaccurate information using the available review controls.
- Do not use an unverified value in an application draft.

Extracted information must always be reviewed by the citizen.

### Previous Extraction Results Are Not Available

**Problem:** Previously extracted fields are no longer being offered after a processing retry or document state change.

**Possible cause:** RINAVI exposes extracted fields only while the document is in the processed state.

**What to do:**
- Check the document's current processing status.
- Review the latest processing result.
- Retry processing when appropriate.
- Do not assume older extraction values remain valid after a failed retry.

## Consent and Profile Issues

### An Operation Is Blocked

**Problem:** RINAVI does not allow a particular operation to continue.

**Possible cause:** The consent required for that operation is missing, withdrawn or no longer active under the current policy.

**What to do:**
- Review the relevant consent purpose.
- Understand why the permission is needed.
- Provide consent only when comfortable with the stated purpose.
- Retry the operation after the required permission is active.

### New Drafts Are Not Pre-Filled

**Problem:** A new application draft starts without information from the saved profile.

**Possible cause:** Profile storage consent is not currently active.

**What to do:**
- Review the `profile.storage` consent status.
- Understand the purpose of profile storage.
- Restore the permission only if you choose to do so.
- Enter the required information manually where profile pre-filling is unavailable.

Withdrawing profile storage consent does not automatically delete the existing profile or information already present in drafts.

## Application Preparation Issues

### Required Information Is Missing

**Problem:** An application draft cannot pass validation.

**Possible cause:** One or more required fields or supporting documents have not been provided or confirmed.

**What to do:**
- Review the validation messages.
- Identify the missing fields or evidence.
- Provide the required information where available.
- Verify the information against the relevant official requirements.

RINAVI's validation checks application completeness against its configured service-pack rules. It does not establish government eligibility.

### Application Packet Could Not Be Prepared

**Problem:** The application packet cannot be generated or displayed.

**Possible causes:**
- Incomplete application information.
- Missing or invalid supporting evidence.
- Network or backend errors.
- An unavailable or inaccessible application record.

**What to do:**
- Review the application draft.
- Resolve the reported validation issues.
- Check the application's current state.
- Retry the operation when the underlying issue is resolved.

A prepared packet is not an application submitted to a government portal.

## Case Tracking Issues

### Case Tracking Is Unavailable

**Problem:** RINAVI does not allow a case-related operation.

**Possible cause:** The `locker.tracking` consent required for the operation is not active.

**What to do:**
- Review the relevant consent status.
- Confirm whether case tracking is needed.
- Provide the required permission only when comfortable with its purpose.

## Account and Data Issues

### Account Export Does Not Contain All Information

**Problem:** An exported account record does not include uploaded documents or profile values.

**Possible cause:** The current V1 account export contains user and consent records only.

**What to do:**
- Understand the documented export limitation.
- Use the available document and profile management controls where applicable.
- Do not treat the current export as a complete copy of all stored information.

### Deleted Information Still Appears in Audit Records

**Problem:** Some audit records remain after account or data deletion.

**Possible cause:** Security-related audit records may be retained separately from ordinary user information.

**What to do:**
- Review the data lifecycle and privacy documentation.
- Distinguish retained audit evidence from active user documents and profile records.
- Report unexpected retention or exposed personal information through the appropriate support or security channel.

## Local Development and Demo Issues

### Application Services Are Unavailable

**Problem:** The local application does not load or connect to its backend.

**Possible causes:**
- Backend or frontend service is not running.
- Database service is unavailable.
- Incorrect environment configuration.
- Container startup or networking failure.

**What to do:**
- Check that the required local services are running.
- Review the startup output and application logs.
- Verify the local environment configuration.
- Consult the Developer Guide and Deployment & Operations documentation.

Do not use real citizen documents when troubleshooting development or demo environments.

## Reporting an Unresolved Issue

When an issue cannot be resolved using this guide, contributors should provide:

- A clear description of the problem.
- The affected application area.
- Steps to reproduce the issue.
- Expected and actual behavior.
- Relevant error messages with sensitive information removed.
- The environment in which the issue occurred.

Use synthetic data when reporting or reproducing application issues.

Security vulnerabilities must be reported through the private process described in `SECURITY.md`, not through ordinary public bug reports.

## Related Documentation

- User Guide
- Developer Guide
- API Reference
- Security & Privacy
- Data Lifecycle & User Rights
- Known Limitations & Unsupported Functionality
- Security Disclosure & Vulnerability Reporting

## Guiding Principle

**Every error should help the user understand what happened, why it happened and what they can safely do next.**