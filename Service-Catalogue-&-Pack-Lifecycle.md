# Service Catalogue & Pack Lifecycle

## Overview

The RINAVI Service Catalogue is responsible for organising the government services supported by the application.

Each service is represented through a structured, versioned service pack containing service information, application fields, document requirements, and citizen-facing guidance.

The catalogue allows RINAVI to introduce additional services without having to rebuild the application's core workflow for every government service.

## Service Catalogue Structure

RINAVI organises service definitions into two main categories:

### 1. Published Services

Published services are stored under:

```text
catalog/services/
```

These services are loaded by the backend and made available through the application's service catalogue.

Each published service contains:
- Service metadata.
- A record of its latest version.
- Version-specific service packs.
- Official information sources.

### 2. Candidate Services

Candidate services are stored under:

```text
catalog/candidates/
```

This directory contains service packs that are being researched, prepared, or evaluated.

Candidate services are not available in the application. They are not selectable by citizens and cannot be used to create application drafts.

A candidate is a proposal, not a promise that the service will be supported.

## Service Research & Discovery

Every new service should go through a research process before its pack is considered for publication.

The research process focuses on:

- **Service identification:** Understanding what the service provides and which department is responsible for it.
- **Eligibility:** Identifying applicant requirements and relevant conditions.
- **Document requirements:** Establishing which documents are required and which are optional.
- **Application procedure:** Understanding the official application channels and submission steps.
- **Fees and timelines:** Recording officially published charges and indicative processing periods.
- **Official sources:** Collecting government portals, departmental pages, application forms, and other relevant references.
- **Uncertainties:** Recording conflicting information, missing requirements, and details that need further verification.

Official sources should take priority over secondary descriptions. Conflicting information should be disclosed rather than silently resolved through assumptions.

User research also helps determine whether a service is worth adding, particularly its demand, document burden, application friction, and dependence on intermediaries.

## Service Pack Architecture

Each service is represented through two primary files.

### Service Metadata

`service.json` contains information such as:
- Service name and unique identifier.
- Geography and responsible department.
- Latest published version.
- Short service description.
- Search tags.
- Fee and processing-time guidance.
- Official information sources.

### Versioned Service Pack

The version-specific `service_pack.json` contains the structured information required by the application.

Its main components include:

- **Guidance:** Explains the service, eligibility notes, and official application steps.
- **Checklist groups:** Defines the evidence categories required for an application.
- **Form fields:** Defines application fields, their labels, formats, and profile bindings.
- **Declaration:** Contains the citizen-facing declaration associated with application preparation.
- **Service knowledge:** May include rejection reasons, correction instructions, renewal information, complaint channels, and verification details.

Optional knowledge sections are displayed only when the relevant information is available and valid.

## Validation & Quality Checks

Service packs must be validated before they are considered ready for publication.

Validation checks include:
- Correct service identifiers and version references.
- Valid form-field definitions and formats.
- Unique field and checklist-group identifiers.
- Recognised document classifications.
- Valid evidence requirements.
- Correct declaration and guidance structure.
- Valid source URLs and verification dates where supplied.
- Consistency between service metadata and the corresponding pack.

The backend catalog loader validates published service packs when they are loaded. Contract tests also validate candidate packs against the production parser.

A successful test does not automatically publish a candidate service.

## Versioning Strategy

RINAVI uses versioned service packs so that changes to service requirements do not silently alter previously prepared applications.

Versioning follows these principles:

- **Minor changes:** Adding optional service knowledge or additional descriptive information.
- **Major changes:** Adding form fields or changing checklist semantics and other application-relevant requirements.
- **Existing snapshots:** Previously created drafts and cases retain the service-pack version and template snapshot with which they were created.

This allows the catalogue to evolve while preserving the context of earlier application drafts.

## Service Publication Lifecycle

A service generally follows this lifecycle:

1. **Research:** Collect official information and understand the service requirements.
2. **Evaluation:** Assess demand, usability, document requirements, legal fit, and implementation effort.
3. **Candidate creation:** Prepare the service metadata and versioned pack under `catalog/candidates/`.
4. **Validation:** Check the pack's structure, supported fields, evidence classifications, and consistency.
5. **Promotion decision:** Record the decision to support the service after the required evidence and approval gates are satisfied.
6. **Publication:** Move the approved service into `catalog/services/` through a reviewed change.
7. **Demo synchronisation:** Update the static demo's catalogue mirror in the same change.
8. **Maintenance:** Revisit official sources and update the pack when service requirements change.

## Current Catalogue Status

RINAVI currently has one published service:

**Delhi Income Certificate**
- Department: Revenue Department, Government of NCT of Delhi.
- Catalogue version: `1.0.0`.
- Status: Published and available in the application.

The Delhi Domicile Certificate is the current candidate service.

Its candidate pack is maintained separately under `catalog/candidates/`. It is not selectable in RINAVI and has not been promoted to the published catalogue.

Additional services will be considered through the research and evaluation process rather than being added solely to increase the catalogue size.

## Important Boundaries

The Service Catalogue is an information and application-preparation system, not an official government service registry.

RINAVI:
- Does not claim government affiliation or approval.
- Does not independently determine legal eligibility.
- Does not guarantee that a service pack reflects every possible departmental requirement.
- Does not submit applications to government portals.
- Requires citizens to verify current official instructions and complete submission themselves.

The quality of each service pack depends on the accuracy, completeness, and freshness of its underlying sources.

## Future Direction

The catalogue is intended to grow into a broader, source-linked knowledge layer for citizen services.

Future improvements may include richer service guidance, better rejection and correction information, expanded service coverage, and more systematic source verification.

These improvements will be introduced incrementally and must not be represented as existing functionality until implemented and validated.