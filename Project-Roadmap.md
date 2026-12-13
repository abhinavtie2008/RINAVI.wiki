# Project Roadmap

## 1. Our Vision

RINAVI aims to make navigating government services simpler by helping citizens understand requirements, organize supporting documents, and prepare applications.

Our development approach is evidence-led: build a reliable foundation, validate it through controlled use, and expand only when user needs, technical readiness, and the necessary approvals justify it.

The guiding principle remains **Assist-only**: RINAVI prepares and explains; the citizen reviews and submits through official government channels.

## 2. Current Development Stage — V1

RINAVI has established its core V1 foundation around one government-service workflow:

**Delhi e-District — Income Certificate**

The current implementation includes:

- User authentication and WebAuthn passkeys.
- Purpose-specific consent management.
- Document uploads and document-vault management.
- Deterministic document extraction with confidence information and source locators.
- Profile review, correction, and confirmation.
- A versioned service catalog.
- Application drafts and evidence validation.
- Copy-ready Assist packet generation.
- Application tracking through the Application Locker.
- Document and account deletion.
- A redacted audit trail.
- A local Docker demonstration and automated quality checks.

The current product is not a general-purpose government portal. Its service coverage remains deliberately narrow.

For the exact implementation status, see the [Feature Status](https://github.com/abhinavtie2008/RINAVI/blob/main/docs/product/feature-status.md) page in the repository.

## 3. Near-Term Priorities

The immediate priority is to strengthen the existing V1 rather than rapidly expand its feature set.

### 3.1 Product Quality and Reliability

Improve the reliability of the citizen journey through:

- Broader automated browser-journey testing.
- Better failure recovery and error messaging.
- Accessibility verification, including keyboard navigation and screen-reader behaviour.
- Responsive layouts for mobile devices.
- Improved usability on slower or unreliable connections.
- Clear explanations of unsupported files and unresolved evidence.

The application must communicate accurately what it has processed, what remains incomplete, and what the citizen needs to do next.

### 3.2 Privacy and Security Readiness

Continue strengthening the existing safeguards:

- Purpose-specific consent enforcement.
- Reliable deletion and data-erasure behaviour.
- Document-processing isolation: PDF parsing already runs in a separate child process with a hard timeout and memory, CPU and concurrency limits. Moving parsing out of the upload request into a background queue remains future work.
- Secure authentication and session management.
- Backup and restoration verification.
- Restricted-value scanning before any applicable pilot.
- Clear operational and incident-response procedures.

### 3.3 Discovery and User Feedback

Understand how people currently navigate government-service applications and where they encounter difficulties.

Discovery work should distinguish observed user problems from assumptions. Synthetic specimens must be used for product walkthroughs under the applicable research and consent process.

Findings will help prioritize improvements based on actual user needs.

## 4. Phase A — Controlled Synthetic Pilot

The next major product milestone is readiness for a controlled synthetic-data pilot.

The current Phase A review scope is designed around:

- One operator-controlled local machine.
- No internet-facing application deployment or remote participant access.
- Adult supervised volunteers.
- Synthetic SPECIMEN documents only.
- Assist-only functionality.
- No government-portal interaction or automated submission.
- Notes only, with no audio, video, or screen recording.
- English as the language of operation.

This phase is intended to evaluate usability, comprehension, trust, and workflow friction. It is not a public launch or authorization to process real citizen documents.

**The pilot is not yet authorized.** Discovery, qualified legal/privacy review, operational preparation, and the applicable launch-readiness gates must be completed separately.

## 5. Learning After the Pilot

Once the controlled synthetic pilot is completed and its findings have been evaluated, RINAVI can select the next development priorities.

Potential improvements include:

### 5.1 Hindi Comprehension Layer

Introduce the Hindi comprehension approach described in ADR-0006.

The intended design keeps English as the language of record while providing Hindi explanations for selected consent, privacy, validation, declaration, and official-channel guidance.

The Hindi layer is planned and not yet implemented. Participant-facing translations will require appropriate human review before non-English sessions.

### 5.2 Additional Government Services

Expand beyond the Delhi income-certificate workflow.

The existing service-pack roadmap identifies the domicile certificate as a candidate for consideration.

Every additional service will require verified official sources, its own requirements, evidence definitions, implementation, and testing.

### 5.3 OCR and Image Document Support

Evaluate whether image-based evidence processing is necessary for the next product stage.

Any OCR implementation must be assessed for accuracy, privacy, data handling, resource limits, and security before it becomes part of the application.

### 5.4 Improved Error Recovery

Develop clearer explanations and recovery guidance for application errors, incomplete evidence, and rejection-related situations.

These capabilities must remain advisory and must not imply that RINAVI controls government decisions.

## 6. Long-Term Product Directions

Beyond V1, RINAVI's broader roadmap contains several proposed product tracks.

These are future directions, not currently implemented modules.

**RINAVI Companion**

A planned browser extension designed to guide citizens through government portals. Its future direction includes contextual guidance and permission-controlled assisted filling, subject to portal permissions, legal review, and a dedicated security assessment.

**RINAVI Resolve**

A planned advisory capability for helping citizens understand application errors, rejections, and possible recovery or grievance pathways.

**RINAVI Intelligence Engine**

A proposed service-knowledge capability intended to organize government-service information, official sources, requirements, and validation rules.

**RINAVI Professional**

A planned multi-client workspace direction for professionals and organizations that assist citizens with government-service applications.

**RINAVI ReadyQueue**

A planned appointment-readiness direction intended to help citizens prepare for appointment-based government processes.

Each track requires its own proposal, scope definition, dependencies, and applicable reviews before implementation.

## 7. Real-Data and Wider Deployment

Processing real citizen documents and expanding beyond the current controlled environment represent separate development and approval milestones.

A successful synthetic pilot does not automatically authorize either.

Before real-data use or wider deployment, RINAVI must address the applicable requirements for:

- Legal and privacy compliance.
- Data protection and retention.
- Database and document-storage security.
- Encryption and encryption-key management.
- Backup, restoration, and deletion.
- Hosting and infrastructure-provider assessment.
- Operational security and incident response.
- Any new third-party integrations or processing services.

Any proposed government-portal integration or automated interaction also requires a separate assessment and the necessary authorization.

## 8. How We Prioritize Development

RINAVI follows a few principles when deciding what to build next:

1. **Solve verified problems:** Prioritize genuine citizen difficulties rather than adding features for appearance.
2. **Strengthen the foundation:** Reliability, accessibility, privacy, and security come before unnecessary expansion.
3. **Keep development evidence-led:** Use testing, discovery findings, and controlled-pilot feedback.
4. **Respect product boundaries:** New features must preserve citizen control and the Assist-only scope unless a separately reviewed decision changes it.
5. **Separate plans from implementation:** A roadmap proposal is not an implemented feature or a delivery commitment.
6. **Review before expanding:** New services, data processing, integrations, and deployment environments require appropriate technical and human approval.

## 9. Follow Project Progress

For the detailed engineering sequence and current implementation records, consult:

- [Feature Status](https://github.com/abhinavtie2008/RINAVI/blob/main/docs/product/feature-status.md)
- [Module Registry](https://github.com/abhinavtie2008/RINAVI/blob/main/docs/product/modules.md)
- [Build Masterplan](https://github.com/abhinavtie2008/RINAVI/blob/main/docs/planning/build-masterplan.md)
- [V1 Execution Plan](https://github.com/abhinavtie2008/RINAVI/blob/main/docs/planning/v1-execution-plan.md)
- [Pilot Readiness](https://github.com/abhinavtie2008/RINAVI/blob/main/docs/compliance/wp8-pilot-readiness.md)

The roadmap will evolve as implementation progresses, user evidence becomes available, and the project's technical and approval requirements change.

---

*Our priority is not to build the most features as quickly as possible. It is to build a reliable, trustworthy foundation that genuinely makes government-service preparation easier for citizens.*