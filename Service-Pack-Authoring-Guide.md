# Service Pack Authoring Guide

## Overview

Service packs define the government-service information and application-preparation requirements supported by RINAVI.

Each pack describes a specific service, its required information, supporting documents, validation rules and official references.

This guide establishes the development standards for creating and maintaining service packs while preserving accuracy, consistency and RINAVI's Assist-only model.

## Before Creating a Service Pack

A new service should not be added simply because its application form is available online.

Before development begins:

- Identify the citizen problem the service pack is intended to address.
- Research the service using authoritative government sources.
- Verify the application process and supporting-document requirements.
- Identify conflicting, outdated or unavailable information.
- Evaluate whether the service fits RINAVI's current product scope.
- Record the research evidence and unresolved questions.
- Obtain the necessary product-owner decision before proceeding.

Service expansion should be evidence-led rather than driven by assumptions about demand.

## Service Pack Structure

Every service pack should follow the repository's established catalogue contract and schema.

Its definition should cover:

- **Identity:** Service name, identifier, category and version.
- **Description:** Purpose and scope of the government service.
- **Applicant information:** Fields needed to prepare the application.
- **Evidence requirements:** Documents or supporting evidence associated with the service.
- **Validation:** Deterministic checks for missing or invalid information.
- **Official references:** Government sources supporting the documented requirements.
- **Verification metadata:** Last-checked date and relevant source information.

Pack definitions should remain declarative wherever possible. A service pack must not become an independent mechanism for making eligibility decisions or interacting with government portals.

## Field Design

Application fields should be based on the relevant official service requirements.

Each field should have a clear purpose and an appropriate definition, including:

- Stable field identifier.
- Citizen-facing label and description.
- Expected data type and format.
- Required or optional status.
- Applicable validation rules.
- Supporting evidence or provenance requirements, where relevant.

Field identifiers should remain stable across compatible updates.

Validation should identify missing or incorrectly formatted information without claiming that a citizen is eligible for a government benefit or certificate.

## Evidence Group Design

Evidence requirements describe the documents that may support an application.

Contributors should:

- Organize evidence into meaningful groups.
- Clearly distinguish mandatory and optional evidence.
- Document acceptable alternatives where official sources establish them.
- Avoid inventing document requirements.
- Identify unresolved or conflicting instructions.
- Ensure that document guidance does not imply government verification has taken place.

Where official information is ambiguous, the pack should preserve that uncertainty rather than introduce an unsupported rule.

## Validation and Testing

Before a pack is proposed for publication, it should undergo the relevant validation process.

This includes:

- Catalogue schema validation.
- Identifier and version consistency checks.
- Required-field and evidence-group validation.
- Contract tests for the pack.
- Loader compatibility checks.
- Verification of official source references.
- Regression testing to ensure existing published services continue to work.

Tests should use synthetic SPECIMEN information only.

A pack passing technical validation does not establish that its requirements are legally or officially correct. Research verification and product approval remain separate responsibilities.

## Candidate and Published Packs

RINAVI distinguishes between candidate packs and published service packs.

### Candidate Packs

Candidate packs are under research, development or review.

They may contain incomplete requirements or unresolved evidence and must not be represented as available services.

Candidate packs are maintained separately from the catalogue directory used by the application.

### Published Packs

Published packs have completed the required research, validation and approval process.

Only packs placed in the application's published service catalogue are eligible to be loaded by the application.

Promotion requires an explicit review of the candidate's evidence, tests, compatibility and documentation.

The existence of a candidate pack does not automatically make the service available to citizens.

## Versioning and Updates

Every service pack should have a version that reflects its changes.

Updates should:

1. Identify the affected service requirements.
2. Recheck the relevant official sources.
3. Document the reason for the change.
4. Update the pack definition and verification metadata.
5. Run the appropriate validation and contract tests.
6. Review compatibility with existing application workflows.
7. Record the change through a focused pull request.

Material changes to required fields, evidence or validation rules should receive particular attention because they may affect existing application drafts.

## Pull Request Expectations

A service-pack contribution should include:

- The reason for introducing or updating the pack.
- Supporting official-source references.
- A summary of fields and evidence requirements.
- Outstanding uncertainties or limitations.
- Relevant validation and test results.
- Any required documentation changes.

Contributions should remain focused and must not silently expand the supported service scope.

## Current Catalogue

RINAVI currently has one published service pack:

- **Delhi Income Certificate:** Published catalogue version `1.0.0`.

The Delhi Domicile Certificate exists as a candidate pack and is not currently loaded by the application.

Additional service packs require separate research, evidence validation and an explicit promotion decision.

## Boundaries

Service packs must preserve RINAVI's Assist-only purpose.

They must not:

- Submit applications to government portals.
- Access government accounts or authenticated portal sessions.
- Store portal passwords or handle OTPs or CAPTCHAs.
- Claim guaranteed eligibility or approval.
- Present unofficial information as verified government requirements.
- Introduce runtime LLM-based extraction, validation or eligibility decisions.

Any future portal integration or automated interaction requires separate permission, security and legal review.

## Guiding Principle

**A service pack is only as reliable as the evidence behind it. Every requirement must be explainable, every rule must be testable, and every published service must have a clear verification history.**