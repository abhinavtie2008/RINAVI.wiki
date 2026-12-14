# Release History & Versioning

## Overview

RINAVI uses versioning and release documentation to track how the platform evolves over time.

This page explains the project's approach to software versioning, service-pack versioning, change tracking and release communication.

The objective is to make changes traceable, maintain compatibility and provide contributors with a clear understanding of what has changed between versions.

## Versioning Principles

RINAVI follows a structured approach to version management.

Versions should help identify:

- The current state of the application.
- Significant changes to functionality.
- Bug fixes and improvements.
- Breaking changes and compatibility requirements.
- Changes to individual government-service packs.

Application versions and service-pack versions are managed separately because they represent different parts of the system.

## Application Versioning

Application versions identify changes to the RINAVI platform itself.

The project should use Semantic Versioning when formal application releases are introduced:

`MAJOR.MINOR.PATCH`

- **MAJOR:** Introduces incompatible changes to existing functionality or interfaces.
- **MINOR:** Introduces new functionality while maintaining backward compatibility.
- **PATCH:** Includes backward-compatible bug fixes and maintenance improvements.

Pre-release identifiers may be used when distributing release candidates or testing versions before a stable release.

Version numbers should only be assigned through an intentional release decision.

## Service Pack Versioning

Each government-service pack maintains its own version independently of the application.

This allows individual service requirements, fields, evidence groups and validation rules to evolve without necessarily requiring a new major application release.

For example:

- Delhi Income Certificate: `1.0.0`

Service-pack updates should reflect the nature of the change, including corrections, additional requirements or changes that affect compatibility with existing application drafts.

Changes to official requirements should also update the pack's verification metadata and supporting evidence.

## Changelog

RINAVI maintains a central `CHANGELOG.md` file in the repository.

The changelog records meaningful changes to the project, including:

- New functionality.
- Improvements to existing workflows.
- Bug fixes.
- Security and privacy improvements.
- Changes to service packs.
- Deprecated or removed functionality.

The changelog should describe what changed and, where useful, reference the relevant pull request or implementation evidence.

Only merged changes should be described as completed work.

Proposed changes and open pull requests must not be presented as released functionality.

## Release Preparation

Before a formal release, the project should undergo a release-readiness review.

This should include:

1. Reviewing the changes included in the release.
2. Verifying relevant automated tests and CI checks.
3. Checking application and service-pack compatibility.
4. Reviewing security and privacy implications.
5. Updating the changelog and relevant documentation.
6. Identifying known limitations and outstanding issues.
7. Confirming the release scope and version.
8. Obtaining the necessary project-owner approval.

A successful CI run alone does not authorize a product release or operational deployment.

## Release Communication

Release notes should communicate changes in a way that is understandable to both contributors and users.

They should highlight:

- New capabilities.
- Improvements and bug fixes.
- Changes to supported services.
- Known limitations.
- Breaking changes or migration requirements.
- Important security and privacy updates.

Release communication must not describe planned or partially implemented functionality as available.

## Compatibility and Migration

Changes to APIs, database schemas, application workflows or service-pack contracts may affect compatibility.

When such changes are introduced:

- Identify affected components.
- Document required migrations.
- Test compatibility against supported environments.
- Update API and developer documentation.
- Preserve existing user data where the migration design requires it.
- Document any behavior that cannot remain backward compatible.

Database migrations should be tested before being used in a production environment.

## Current Release Status

RINAVI is under active development.

The repository currently maintains an `Unreleased` section in `CHANGELOG.md`; no formal application release has been recorded in the project changelog.

The published Delhi Income Certificate service pack maintains its own catalogue version, independently of the application's release status.

Future formal releases should be documented through the repository's release process and accompanied by appropriate change notes.

## Documentation Maintenance

When a meaningful change is merged:

- Update `CHANGELOG.md` where appropriate.
- Update affected Wiki pages.
- Update the feature-status documentation if implementation status changes.
- Update service-pack documentation when catalogue requirements change.
- Preserve historical release information.

The Wiki describes the project, while the repository changelog remains the primary record of development changes.

## Guiding Principle

**Every release should be traceable, every meaningful change should be documented, and every version should represent functionality that has actually been implemented and verified.**