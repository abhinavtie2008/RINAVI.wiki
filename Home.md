<html>
<body>
<!--StartFragment--><h1><span>RINAVI Portal</span></h1><h3><span>Understand. Prepare. Navigate. Manage.</span></h3><p><strong><span>RINAVI</span></strong><span> is an independent, assist-only citizen-services platform being developed to simplify the way people understand, organise and prepare for government-service applications.</span></p><p><span>Navigating government services can be confusing. Citizens often have to figure out which service applies to them, understand eligibility and documentation requirements, organise supporting documents, and manually transfer information into application forms.</span></p><p><span>RINAVI aims to bring these preparation activities together in one accessible, structured and citizen-controlled experience.</span></p><blockquote><p><strong><span>Our principle:</span></strong><span> Make government-service preparation easier without taking control away from the citizen.</span></p></blockquote><div><hr></div><h2><span>What is RINAVI?</span></h2><p><span>RINAVI is being designed as a citizen-side assistance layer that helps people move through the administrative preparation process.</span></p><p><span>The long-term vision is to help citizens:</span></p><ul><li><p><strong><span>Understand</span></strong><span> — Discover relevant services and understand their requirements.</span></p></li><li><p><strong><span>Prepare</span></strong><span> — Organise documents, review extracted information and prepare application data.</span></p></li><li><p><strong><span>Navigate</span></strong><span> — Understand application workflows and receive step-by-step guidance.</span></p></li><li><p><strong><span>Manage</span></strong><span> — Organise prepared applications, records, acknowledgements and follow-up tasks.</span></p></li></ul><p><span>RINAVI is intended to complement existing public-service infrastructure, not replace government departments or official portals.</span></p><h2><span>Current Development Status</span></h2><p><span>RINAVI is under active development. Its first version focuses on a narrow, assist-only workflow.</span></p><p><strong><span>V1 currently focuses on:</span></strong></p><ul><li><p><span>A Delhi e-District Income Certificate preparation workflow.</span></p></li><li><p><span>Citizen profiles and reusable, user-confirmed information.</span></p></li><li><p><span>Document upload, deterministic extraction and document classification.</span></p></li><li><p><span>Document checklists and missing-information identification.</span></p></li><li><p><span>Application draft preparation and validation.</span></p></li><li><p><span>Copy-ready application preparation packets.</span></p></li><li><p><span>Application case organisation and audit history.</span></p></li><li><p><span>Consent, access control and privacy-oriented safeguards.</span></p></li></ul><p><span>The V1 implementation is substantially complete within its original scope. Remaining work focuses on quality assurance, accessibility verification, operational readiness and required independent review.</span></p><p><strong><span>Important:</span></strong><span> Current implementation status does not mean that a wider or real-data pilot has been authorised.</span></p><h2><span>Product Ecosystem</span></h2><p><span>RINAVI is planned as a collection of connected capabilities rather than a single application.</span></p><p><span>The following modules represent the broader product vision. Future modules are planned concepts and should not be interpreted as currently implemented features.</span></p>
Module | Purpose | Status
-- | -- | --
RINAVI Portal | Core citizen-services preparation platform | V1 implemented; hardening ongoing
Intelligence Engine | Shared service knowledge, document intelligence and workflow reasoning | Planned
RINAVI Companion | Browser-based guidance and user-approved assistance on supported portals | Planned
RINAVI Resolve | Help with application errors, document rejections and interrupted workflows | Planned
RINAVI Professional | Case-management workspace for institutions and service professionals | Planned
RINAVI ReadyQueue | Appointment readiness and authorised availability-coordination ecosystem | Planned

<p><span>For broader product information, architecture explanations and contributor guidance, explore the pages in this Wiki.</span></p><div><hr></div><h3><span>Building a simpler way to navigate public services.</span></h3><p><strong><span>RINAVI Portal</span></strong><br><em><span>An independent initiative focused on making citizen-service preparation more accessible, understandable and organised.</span></em></p><!--EndFragment-->
</body>
</html># RINAVI Portal

### Understand. Prepare. Navigate. Manage.

**RINAVI** is an independent, assist-only citizen-services platform being developed to simplify the way people understand, organise and prepare for government-service applications.

Navigating government services can be confusing. Citizens often have to figure out which service applies to them, understand eligibility and documentation requirements, organise supporting documents, and manually transfer information into application forms.

RINAVI aims to bring these preparation activities together in one accessible, structured and citizen-controlled experience.

> **Our principle:** Make government-service preparation easier without taking control away from the citizen.

---

## What is RINAVI?

RINAVI is being designed as a citizen-side assistance layer that helps people move through the administrative preparation process.

The long-term vision is to help citizens:

- **Understand** — Discover relevant services and understand their requirements.
- **Prepare** — Organise documents, review extracted information and prepare application data.
- **Navigate** — Understand application workflows and receive step-by-step guidance.
- **Manage** — Organise prepared applications, records, acknowledgements and follow-up tasks.

RINAVI is intended to complement existing public-service infrastructure, not replace government departments or official portals.

## Current Development Status

RINAVI is under active development. Its first version focuses on a narrow, assist-only workflow.

**V1 currently focuses on:**
- A Delhi e-District Income Certificate preparation workflow.
- Citizen profiles and reusable, user-confirmed information.
- Document upload, deterministic extraction and document classification.
- Document checklists and missing-information identification.
- Application draft preparation and validation.
- Copy-ready application preparation packets.
- Application case organisation and audit history.
- Consent, access control and privacy-oriented safeguards.

The V1 implementation is substantially complete within its original scope. Remaining work focuses on quality assurance, accessibility verification, operational readiness and required independent review.

**Important:** Current implementation status does not mean that a wider or real-data pilot has been authorised.

## Product Ecosystem

RINAVI is planned as a collection of connected capabilities rather than a single application.

The following modules represent the broader product vision. Future modules are planned concepts and should not be interpreted as currently implemented features.

| Module | Purpose | Status |
|---|---|---|
| RINAVI Portal | Core citizen-services preparation platform | V1 implemented; hardening ongoing |
| Intelligence Engine | Shared service knowledge, document intelligence and workflow reasoning | Planned |
| RINAVI Companion | Browser-based guidance and user-approved assistance on supported portals | Planned |
| RINAVI Resolve | Help with application errors, document rejections and interrupted workflows | Planned |
| RINAVI Professional | Case-management workspace for institutions and service professionals | Planned |
| RINAVI ReadyQueue | Appointment readiness and authorised availability-coordination ecosystem | Planned |

Explore the individual module pages:

- [[Product Overview]]
- [[Product Modules]]
- [[RINAVI Intelligence Engine]]
- [[RINAVI Companion]]
- [[RINAVI Resolve]]
- [[RINAVI Professional]]
- [[RINAVI ReadyQueue]]

## Technology and Architecture

The current V1 follows a modular-monolith architecture.

**Primary technologies:**
- Frontend: Next.js and TypeScript
- Backend: Python and FastAPI
- Database: SQLite for local development, with PostgreSQL parity in CI
- Infrastructure: Docker and Docker Compose
- Testing: Automated backend, frontend and end-to-end testing

The architecture is intended to provide a stable foundation for future capabilities while keeping the current implementation maintainable.

Future modules will be introduced through deliberate architectural decisions rather than by prematurely expanding the existing system.

Explore:
- [Build Masterplan](https://github.com/abhinavtie2008/RINAVI/blob/main/docs/planning/build-masterplan.md)
- [V1 Execution Plan](https://github.com/abhinavtie2008/RINAVI/blob/main/docs/planning/v1-execution-plan.md)

## Our Principles

Every part of RINAVI should follow these principles:

1. **Citizen control:** The citizen reviews and remains responsible for their applications and submissions.
2. **Transparency:** Requirements, sources, extracted information and uncertainty should be visible.
3. **Privacy by design:** Collect and retain only the information necessary for the intended purpose.
4. **Human oversight:** Important actions should remain under explicit user control.
5. **Accessibility:** The platform should be understandable and usable by people with different abilities and levels of digital literacy.
6. **Reliability:** High-consequence checks should use clear, testable and deterministic rules wherever appropriate.
7. **Responsible integration:** External portal interactions and integrations must respect applicable permissions, policies and legal requirements.

## Security, Privacy and Trust

RINAVI is being developed with a strong emphasis on privacy, security and responsible handling of citizen information.

The current product boundary is deliberately assist-only:

- RINAVI does not submit applications on behalf of citizens.
- It does not access or operate government portals.
- It does not store government portal passwords.
- It does not handle OTPs or CAPTCHAs.
- It does not claim government affiliation or endorsement.

Any future portal integration or assisted autofill capability will require its own technical, security and permission assessments.

Real-data pilot activities remain subject to the required independent legal, privacy and operational reviews.

Relevant documentation:
- [Pilot Readiness](https://github.com/abhinavtie2008/RINAVI/blob/main/docs/compliance/wp8-pilot-readiness.md)
- [Pilot Runbook](https://github.com/abhinavtie2008/RINAVI/blob/main/docs/compliance/pilot-runbook.md)
- [Accessibility Audit](https://github.com/abhinavtie2008/RINAVI/blob/main/docs/evaluation/accessibility-audit.md)

## Working on RINAVI

RINAVI is being developed with the intention of growing into a collaborative, maintainable open-source-oriented engineering project.

Contributors should be able to understand:
- What the project is trying to achieve.
- How the current system works.
- Which features are already implemented.
- Which capabilities are planned.
- What technical, privacy or external dependencies affect a task.

Before proposing or implementing a major feature, review the existing architecture and product scope.

Use GitHub Issues to discuss actionable bugs and features, Pull Requests for code changes, and Architecture Decision Records for significant technical decisions.

## Explore the Project

| Resource | Description |
|---|---|
| [Source Code](https://github.com/abhinavtie2008/RINAVI) | Main project repository |
| [Build Masterplan](https://github.com/abhinavtie2008/RINAVI/blob/main/docs/planning/build-masterplan.md) | Overall engineering direction |
| [V1 Execution Plan](https://github.com/abhinavtie2008/RINAVI/blob/main/docs/planning/v1-execution-plan.md) | Current version's execution plan |
| [Pilot Readiness](https://github.com/abhinavtie2008/RINAVI/blob/main/docs/compliance/wp8-pilot-readiness.md) | Readiness requirements |
| [Pilot Runbook](https://github.com/abhinavtie2008/RINAVI/blob/main/docs/compliance/pilot-runbook.md) | Controlled pilot process |

For broader product information, architecture explanations and contributor guidance, explore the pages in this Wiki.

---

### Building a simpler way to navigate public services.

**RINAVI Portal**  
*An independent initiative focused on making citizen-service preparation more accessible, understandable and organised.*