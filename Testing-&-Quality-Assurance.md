# Testing & Quality Assurance

## Overview

RINAVI follows a testing and quality-assurance process designed to maintain reliability, security, accessibility, and consistency across the application.

Quality checks cover the frontend, backend, database, service catalog, and complete citizen workflows. Automated tests and continuous integration help identify regressions before changes are merged.

## Testing Philosophy

RINAVI follows a few core testing principles:

- **Reliability first:** Critical citizen workflows must behave predictably and handle failures safely.
- **Security by design:** Authentication, consent, document handling, and data boundaries must be tested.
- **Privacy protection:** Tests must use synthetic data rather than real citizen documents or personal information.
- **Accessibility:** User-facing features should support keyboard navigation, readable layouts, and mobile devices.
- **Evidence-based quality:** A change is considered tested only when the relevant checks have actually been executed.

## Testing Layers

### 1. Backend Testing

The backend test suite uses pytest and covers application logic, API behaviour, database operations, security controls, configuration, and migrations.

Additional checks include linting, static type analysis, dependency vulnerability auditing, and test coverage enforcement.

### 2. Frontend Testing

The frontend uses Vitest and React Testing Library to verify components, user interactions, and application behaviour.

Frontend quality checks also include ESLint, TypeScript validation, and production-build verification.

### 3. Integration Testing

Integration tests verify that different application modules work correctly together, including interactions involving authentication, consent, documents, profiles, and application preparation.

Database behaviour is tested against both SQLite and PostgreSQL to identify differences between database environments.

### 4. End-to-End Testing

RINAVI uses Playwright to test complete user journeys through the application.

The browser test suite covers areas such as:
- Citizen application workflows.
- Mobile layouts and interactions.
- Keyboard navigation and accessibility.
- Document-handling boundaries.
- Offline recovery and low-bandwidth behaviour.
- Application packet and print layouts.

### 5. Security and Dependency Testing

Security-related checks cover sensitive application boundaries, configuration, and dependency vulnerabilities.

Changes involving personal data, authentication, consent, document storage, or permissions require particular attention during testing and review.

## Continuous Integration

RINAVI uses GitHub Actions to automate quality checks.

The CI workflow includes backend tests, PostgreSQL migration checks, frontend tests, dependency audits, Docker validation, and browser-based end-to-end tests.

The workflow runs on pushes to the main branch, pull requests, and manual execution.

A successful local test run does not replace the requirement to verify the relevant GitHub Actions checks before merging.

## Quality Standards

Every contribution should follow these standards:

- New functionality must include appropriate tests.
- Bug fixes should include regression tests.
- Changes to data handling or consent must verify the relevant privacy and permission boundaries.
- Database changes must include appropriate migrations.
- User-facing changes must be checked for accessibility and responsive behaviour.
- Documentation and the static demo must remain consistent with the application.
- Real citizen documents, credentials, production secrets, and personal information must never be used in tests or development fixtures.

## Definition of Done

A change is considered ready for merging when its relevant tests and quality checks have passed, required CI checks are green, and the affected documentation has been updated.

Any check that could not be executed must be clearly identified in the pull request, together with the reason.

For the complete contributor checklist, refer to the repository's `docs/development/definition-of-done.md`.

## Current Quality Focus

RINAVI's quality process prioritises the reliability of existing V1 functionality, correctness of document and application-preparation workflows, protection of citizen data, and consistency between the application and its published service catalog.

Future modules must undergo their own testing and validation before being represented as supported functionality.