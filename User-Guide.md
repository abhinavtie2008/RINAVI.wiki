# User Guide

## 1. Welcome to RINAVI

RINAVI helps citizens understand government-service requirements, organize supporting documents, and prepare application information.

This guide walks through the current V1 workflow, from signing in to preparing an application packet and recording its progress.

**Important:** RINAVI is currently a pre-release project. Its development and planned Phase A pilot use synthetic data only. Do not upload real identity documents, real Aadhaar numbers, or other real personal information.

RINAVI is an independent application, not a government portal. It does not submit applications or act on behalf of government authorities.

## 2. Getting Started

### 2.1 Sign In

The available sign-in method depends on the environment in which RINAVI is running.

Current authentication options include:

- **Passkeys:** WebAuthn-based authentication when enabled.
- **Pilot invitation:** A single-use invitation link in the controlled-pilot configuration.
- **Development sign-in:** An email-based sign-in bypass available only in explicitly enabled local development environments.

Development sign-in is not a public account-registration or production authentication method.

### 2.2 Understand Permissions

RINAVI uses purpose-specific consent. Before a protected feature processes or stores your information, it checks whether the relevant permission is active.

There are four consent purposes:

- `documents.processing` — Allows RINAVI to process uploaded documents.
- `profile.storage` — Allows RINAVI to store and manage profile values.
- `applications.preparation` — Allows RINAVI to prepare application drafts and packets.
- `locker.tracking` — Allows RINAVI to maintain application tracking records.

You can review your permissions and withdraw active consent through the Consent section.

Withdrawing permission prevents new operations that require it. Information already stored is not automatically deleted, so use the relevant deletion controls when you want it removed.

## 3. Uploading Documents

The Document Vault allows you to upload and manage supporting documents.

### Steps

1. Open the Document Vault.
2. Grant **Document Processing** permission when requested.
3. Choose a document from your device.
4. Select **Upload Document**.
5. Wait for the processing result.

### Supported Formats

- PDF — supported for text extraction.
- TXT — supported for text extraction.
- PNG and JPEG — accepted as uploads, but not currently readable by the extraction pipeline.

**Important:** OCR is not configured in the current version. Image uploads therefore remain in `needs_attention` and cannot be used as successfully processed evidence.

Scanned PDFs without a readable text layer may also require a text-based alternative.

### Understanding Document Status

A document can have different processing states:

- **Processed:** RINAVI successfully completed the current processing workflow.
- **Needs Attention:** RINAVI could not successfully process the document or identify usable information.

When a document needs attention, follow the message shown by the application. You may need to upload a text-based PDF or TXT file instead.

You can also delete documents from the vault.

## 4. Creating and Reviewing Your Profile

The Profile section allows you to review information extracted from your documents.

### Steps

1. Open the Profile section.
2. Grant **Profile Storage** permission when requested.
3. Select an eligible processed document.
4. Choose **Use This Document** to promote its extracted values.
5. Review the values displayed in your profile.

Depending on the document, extracted fields may include:

- Full name.
- Father's name.
- Date of birth.
- Gender.
- Address.
- Annual income.

### Reviewing Profile Values

Extracted values require your attention before they should be treated as confirmed information.

Each value can have one of the following states:

- **Needs Review:** The value has been extracted but has not yet been confirmed.
- **Confirmed:** You have reviewed and accepted the value.
- **Needs Re-check:** Its original source has changed or been deleted.

You can:

- **Confirm** a value when it is correct.
- **Correct** a value when the extracted information is inaccurate.
- **Remove** an individual value when you no longer need it.

Where available, RINAVI shows the source document and line locator to help you verify the information.

A corrected value becomes citizen-supplied information rather than retaining the original document as its source. An uncorrected value whose source document is deleted is marked stale and requires another review.

## 5. Exploring Government Services

The Services section contains the government-service definitions currently supported by RINAVI.

### Current Supported Service

**Income Certificate — Delhi**

The service pack includes:

- A service overview.
- Required application fields.
- Supporting-evidence checklists.
- Official-source references.
- Guidance about the official application process.
- An application form template.

The catalog currently contains one service pack. Other government services should not be assumed to be available.

### Reviewing a Service

1. Open the Services section.
2. Select **Income Certificate (Delhi)**.
3. Review the service description.
4. Check the required fields.
5. Examine the evidence checklist.
6. Read the official-channel guidance.
7. Choose **Start Application** when you are ready to prepare a draft.

Information such as fees and processing times is based on the available service sources. Indicative processing times are not guarantees of government action or approval.

## 6. Preparing an Application

The Applications section helps you prepare a working application draft using information from your profile and supporting documents.

### Step 1 — Start a Draft

1. Open the Services section or Applications section.
2. Select the Delhi Income Certificate service.
3. Grant **Application Preparation** permission when requested.
4. Start a new application draft.

### Step 2 — Review Application Fields

RINAVI can populate fields using confirmed profile values when the required profile-storage permission is active.

If you later withdraw the profile-storage permission, RINAVI stops pre-filling from your profile, but values already in a draft are not erased; delete the draft if you want them removed.

You can review and edit individual fields.

Check every value carefully. Do not assume that extracted information is correct simply because it appears in the draft.

### Step 3 — Attach Supporting Documents

The application contains an evidence checklist divided into groups.

For each group:

1. Review the supporting evidence required.
2. Select an eligible processed document from your vault.
3. Attach it to the appropriate group.
4. Verify that the document is linked correctly.

RINAVI checks document classifications against the requirements of each evidence group. A document that does not satisfy the allowed classifications cannot be attached to that group.

### Step 4 — Review the Declaration

Review the declaration text included in the application template.

The application allows you to record your declaration confirmation. This is a local preparation step; it does not submit or certify anything to the government.

### Step 5 — Validate the Draft

RINAVI performs deterministic checks against the service pack.

It identifies issues such as missing information and unresolved supporting evidence.

Resolve the highlighted issues before proceeding. An incomplete draft cannot be finished as a completed packet.

## 7. Reviewing and Exporting Your Application Packet

Once the draft has passed its validation checks, you can review the prepared packet.

The packet contains:

- Application field values.
- Supporting-document information.
- Declaration text.
- Official-channel instructions.
- A clear notice that the packet is not an application submission.

You can use the preview to inspect the prepared information and print the completed packet through your browser.

**Remember:** Exporting or printing an Assist packet does not submit your application.

## 8. Submitting Through the Official Government Portal

RINAVI does not submit applications.

After reviewing your packet:

1. Open the relevant official government portal independently.
2. Sign in using your own credentials.
3. Complete the official application process.
4. Enter or upload the information and documents requested by the portal.
5. Review the application before submitting it.
6. Save the reference or acknowledgement number provided by the portal.

RINAVI does not access your portal session, store your portal password, handle OTPs or CAPTCHAs, or retrieve submission results.

The citizen remains responsible for official submission.

## 9. Tracking Your Application

The Application Locker allows you to maintain a record of your prepared applications.

### Getting Started

1. Finish a validated application draft.
2. Grant **Application Tracking** permission when requested.
3. RINAVI creates a frozen case record from the completed packet.
4. Open the Case Locker to view the record.

### Recording Application Progress

You can manually record events such as:

- Application submitted.
- Application acknowledged.
- Outcome received.
- Deadline updated.
- Application abandoned.
- Application status uncertain.

You can also maintain reference numbers, acknowledgement numbers, deadlines, and personal outcome notes.

**Important:** These updates are entered by you. RINAVI does not monitor government portals or automatically retrieve application status.

When you are unsure whether a submission succeeded, check the official portal before attempting another submission. RINAVI cannot determine what happened there.

### Applying Again

The Application Locker also provides an **Apply Again** option, allowing you to start another draft using information from a previous application.

Suggested supporting documents from an earlier application can help you review which evidence may be reusable. You should verify that every document remains suitable for the new application.

## 10. Managing and Deleting Your Information

RINAVI provides deletion controls for different categories of stored information.

You can delete:

- Individual documents from the Document Vault.
- Individual profile values or all stored profile values.
- Individual application drafts or all drafts.
- Individual application cases or all cases.
- Your account.

Deletion controls remain available even after the relevant consent has been withdrawn.

Some redacted audit records remain after deletion as part of the application's security record.

### Account Export Limitation

The current account export is partial. It includes the account record and consent history, but does not include documents or profile values.

It should not be treated as a complete copy of all your RINAVI information.

## 11. Common Issues and Troubleshooting

### A document shows Needs Attention

The document may be unsupported, unreadable, or lack an extractable text layer.

Try a text-based PDF or TXT file. Image OCR is not currently available.

### Extracted information is incorrect

Open your Profile section, compare the value with the source document, and use **Correct** to update it.

Do not confirm a value until you have reviewed it.

### A value is marked Needs Re-check

The original source document may have been deleted or changed. Review the information again before using it.

### An application cannot be completed

Check the validation messages in your draft. Missing fields, unresolved evidence groups, or other validation issues must be resolved before finishing.

### A feature requests permission

Grant the relevant purpose-specific consent if you agree to allow that operation. Review your active permissions in the Consent section.

### Your application status has not changed

RINAVI does not fetch status from government portals. Open the official portal and enter the latest information into your Application Locker manually.

## 12. Important Usage Boundaries

While using the current RINAVI version, remember:

- Use synthetic specimen information only in development and controlled demonstrations.
- Do not upload real citizen documents or real Aadhaar numbers.
- Do not enter government-portal passwords, OTPs, or CAPTCHA solutions into RINAVI.
- Review extracted information before confirming it.
- Verify official requirements through the relevant government source.
- Do not treat RINAVI's evidence checks as an official eligibility decision.
- Always complete and submit applications independently through the official government process.

## 13. Related Documentation

For additional information, refer to:

- [System Architecture](https://github.com/abhinavtie2008/RINAVI/wiki/System-Architecture)
- [Developer Guide](https://github.com/abhinavtie2008/RINAVI/wiki/Developer-Guide)
- [Glossary](https://github.com/abhinavtie2008/RINAVI/wiki/Glossary)
- [Frequently Asked Questions](https://github.com/abhinavtie2008/RINAVI/wiki/Frequently-Asked-Questions-(FAQs))
- [Project Roadmap](https://github.com/abhinavtie2008/RINAVI/wiki/Project-Roadmap)
- [Security & Privacy](https://github.com/abhinavtie2008/RINAVI/wiki/Security-&-Privacy)
- [Feature Status](https://github.com/abhinavtie2008/RINAVI/blob/main/docs/product/feature-status.md)
- [Module Registry](https://github.com/abhinavtie2008/RINAVI/blob/main/docs/product/modules.md)

---

*RINAVI is designed to assist with application preparation while keeping citizens in control. Always review your information and rely on official government channels for final requirements, eligibility, and submission.*