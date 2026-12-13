# Frequently Asked Questions (FAQ)

This page answers common questions about RINAVI, its current capabilities, privacy approach, supported government services, and future development.

## 1. About RINAVI

### What is RINAVI?

RINAVI is an independent, Assist-only citizen-services application designed to help people understand government-service requirements, organize their documents, and prepare applications.

It aims to make the preparation process easier while keeping the citizen in control of every important decision.

### What does the name RINAVI stand for?

RINAVI is the project's product name. It is not presented as an official government programme or government-affiliated initiative.

### Why was RINAVI created?

Government-service applications can involve multiple documents, eligibility-related requirements, supporting evidence, and lengthy forms.

RINAVI aims to reduce the difficulty of preparing these applications by bringing document organization, information review, requirements, and application preparation into one place.

### Is RINAVI a government application?

No. RINAVI is an independent project.

It is not affiliated with, endorsed by, or acting on behalf of any government body, department, or authority.

### Who is RINAVI intended for?

RINAVI is being developed for citizens who need help understanding government-service requirements, organizing supporting documents, and preparing application information.

Its broader product direction also considers professionals and organizations that assist citizens, but those capabilities are planned rather than implemented.

## 2. Features and Functionality

### What can RINAVI do today?

The current V1 implementation includes:

- User authentication using WebAuthn passkeys, with a separate development sign-in option for local development.
- Purpose-specific consent management.
- A document vault for uploading and managing documents.
- Deterministic document text extraction and field identification.
- Profile review, correction, and confirmation.
- A versioned government-service catalog.
- Application drafts and evidence checks.
- Copy-ready application preparation packets.
- An application locker for storing prepared packets and tracking application progress through citizen-entered information.
- Account and document deletion.
- A redacted audit trail.

Refer to the [Feature Status](https://github.com/abhinavtie2008/RINAVI/blob/main/docs/product/feature-status.md) document for the latest implementation status.

### Which government services does RINAVI currently support?

The current service catalog contains one versioned service pack:

**Delhi e-District — Income Certificate**

The architecture supports the addition of further service packs, but additional services should not be assumed to be available until they are implemented and verified.

### Can RINAVI fill out government forms automatically?

Not in V1.

RINAVI prepares application information and provides a copy-ready packet. The citizen must review the information and enter or copy it into the official government portal independently.

### Does RINAVI submit applications?

No. RINAVI does not submit applications on behalf of citizens.

Official submission remains the citizen's responsibility through the relevant government portal.

### Does RINAVI decide whether someone is eligible for a government service?

No. RINAVI can organize requirements and identify missing evidence, but it does not make an authoritative eligibility decision.

The relevant government authority and its official portal remain authoritative.

### Can RINAVI track an application after submission?

RINAVI includes an Application Locker where citizens can preserve a completed packet and record information such as reference numbers, acknowledgement numbers, deadlines, status updates, and personal notes.

This information is entered by the citizen. RINAVI does not automatically retrieve application status from government portals.

### Does RINAVI support scanned documents and images?

Image uploads are accepted, but OCR is not configured in the current document-processing workflow.

Image documents therefore remain in the `needs_attention` state rather than being processed into usable extracted fields.

PDF and TXT are the supported processing formats in the current workflow.

### Does RINAVI use artificial intelligence?

The current document-extraction pipeline is deterministic and rule-based. It does not make calls to an external AI inference service or rely on an LLM.

Future intelligence-related capabilities may be explored separately, but they are not part of the current implementation.

## 3. Privacy and Security

### Does RINAVI store government portal passwords?

No. RINAVI does not store government portal passwords or credentials.

### Does RINAVI handle OTPs or CAPTCHAs?

No. RINAVI does not request, process, relay, solve, or bypass government-portal OTPs or CAPTCHAs.

### Does RINAVI connect directly to government portals?

The current product does not establish portal sessions or make runtime requests to government portals.

It provides service guidance and prepares information that citizens can use independently.

### How does RINAVI handle consent?

RINAVI uses purpose-specific consent. Protected operations must verify that the relevant consent is active before proceeding.

The four current consent purposes are:

- `documents.processing`
- `profile.storage`
- `applications.preparation`
- `locker.tracking`

Citizens can withdraw consent. Withdrawing a permission prevents new operations that require it; it does not automatically erase previously stored information.

### Can citizens delete their documents and account?

Yes. Document and account deletion are implemented, and deletion is designed to remain available even after consent has been withdrawn.

### Are uploaded documents encrypted?

Document blobs use AES-GCM encryption when a storage key is configured. The production pilot configuration requires that key.

However, the ordinary local Docker demonstration does not configure blob encryption by default, and the application's database is not encrypted at rest by the application itself.

Storage protection depends on the deployment configuration. Refer to the [Data Map](https://github.com/abhinavtie2008/RINAVI/blob/main/docs/compliance/data-map.md) for implementation details.

### Does RINAVI send documents to external AI services?

No. The current document-processing pipeline is deterministic and does not send uploaded documents to an external AI inference service.

### Does RINAVI log personal document contents?

The audit system is designed to record relevant application events without storing document contents or personal document values.

## 4. Project Status and Availability

### Is RINAVI publicly launched?

No. RINAVI is still undergoing development and hardening.

The current focus is on implementation quality, legal and privacy review, security verification, and the readiness requirements for a controlled pilot.

### Can people use RINAVI with real government documents?

Real-document use is not currently authorized under the project's V1 development and Phase A scope.

Development and the planned initial controlled pilot use synthetic data. Real-document use requires the applicable legal, privacy, security, and operational gates to be cleared first.

### What is the Phase A pilot?

Phase A is the planned initial controlled usability and trust study.

It is designed around supervised adult volunteers, synthetic specimen documents, and an operator-controlled local environment. It is not a public product launch or a real-document processing pilot.

### Is the GitHub Pages demonstration the actual application?

No. RINAVI has two distinct demonstrations:

- **Web application:** The actual Next.js frontend connected to the FastAPI backend.
- **Static demonstration:** A separate browser-only implementation located under `docs/`, intended to illustrate the citizen workflow.

The static demonstration has no application backend and stores entered information in the visitor's browser storage. It is not the production application.

## 5. Future Development

### What features are planned for the future?

RINAVI's broader roadmap includes several proposed product tracks:

- **RINAVI Companion:** A planned browser extension to guide citizens through government portals and potentially support permission-controlled assisted filling.
- **RINAVI Resolve:** A planned advisory capability for understanding application errors, rejections, and recovery paths.
- **RINAVI Intelligence Engine:** A proposed service-knowledge capability for organizing government-service requirements, sources, and validation rules.
- **RINAVI Professional:** A planned workspace direction for professionals and organizations assisting multiple citizens.
- **RINAVI ReadyQueue:** A planned appointment-readiness capability.

These are future directions, not currently implemented V1 features.

### Will RINAVI eventually support more government services?

That is part of the product direction.

Additional services will require their own service definitions, evidence requirements, source verification, testing, and applicable review before being treated as supported.

### Will RINAVI eventually integrate with DigiLocker?

DigiLocker integration is a possible future direction, but it is not currently implemented. It would require the necessary partner approval and legal review.

### Will RINAVI support multiple Indian languages?

A Hindi comprehension layer has been accepted as a future development decision. The current localization approach keeps English as the language of record while providing reviewed Hindi explanations for selected user-facing content.

The Hindi layer is not yet implemented.

## 6. Contributing and Community

### Is RINAVI open source?

Yes. RINAVI's source code and project documentation are available in its public GitHub repository.

### How can I contribute?

You can contribute by reporting bugs, proposing improvements, writing documentation, adding tests, or submitting code changes.

Start with the [Developer Guide](https://github.com/abhinavtie2008/RINAVI/wiki/Developer-Guide) and the repository's [Contributing Guidelines](https://github.com/abhinavtie2008/RINAVI/blob/main/CONTRIBUTING.md).

### Can I suggest a new government service?

Yes. Suggestions and research proposals can help identify which services should be considered for future service packs.

A suggestion does not automatically make a service part of V1. Each addition needs research, verified requirements, implementation, and testing.

### How can I report a security vulnerability?

Please do not publish sensitive vulnerability details in public GitHub issues.

Follow the private reporting procedure described in RINAVI's [Security Policy](https://github.com/abhinavtie2008/RINAVI/blob/main/SECURITY.md).

## 7. Important Links

- [RINAVI GitHub Repository](https://github.com/abhinavtie2008/RINAVI)
- [Project README](https://github.com/abhinavtie2008/RINAVI/blob/main/README.md)
- [System Architecture](https://github.com/abhinavtie2008/RINAVI/wiki/System-Architecture)
- [Developer Guide](https://github.com/abhinavtie2008/RINAVI/wiki/Developer-Guide)
- [Glossary](https://github.com/abhinavtie2008/RINAVI/wiki/Glossary)
- [Feature Status](https://github.com/abhinavtie2008/RINAVI/blob/main/docs/product/feature-status.md)
- [Module Registry](https://github.com/abhinavtie2008/RINAVI/blob/main/docs/product/modules.md)
- [Contributing Guidelines](https://github.com/abhinavtie2008/RINAVI/blob/main/CONTRIBUTING.md)
- [Security Policy](https://github.com/abhinavtie2008/RINAVI/blob/main/SECURITY.md)

---

*RINAVI is an evolving project. This FAQ describes the current implementation and documented roadmap, not a promise that planned capabilities are already available.*