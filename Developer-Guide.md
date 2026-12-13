# Developer Guide

## 1. Introduction

Welcome to the RINAVI Developer Guide!

This guide explains how to set up the development environment, explore the codebase, run the application, execute tests, and contribute to the project.

RINAVI is an open-source, Assist-only citizen-services application. Contributions should preserve its core principles: citizen control, purpose-specific consent, privacy-conscious data handling, and clear boundaries between implemented and planned functionality.

## 2. Prerequisites

Before setting up RINAVI, make sure you have the following installed:

- **Python 3.14** — Backend development.
- **Node.js 24** — Frontend development.
- **npm** — Frontend dependency management.
- **Git** — Source control.
- **Docker Desktop or another Docker engine with Compose v2** — Required for the PostgreSQL portion of the local quality checks and the Docker demonstration.

You should also be familiar with Python, JavaScript or TypeScript, REST APIs, and basic Git workflows.

## 3. Getting the Source Code

Clone the repository:

```bash
git clone https://github.com/abhinavtie2008/RINAVI.git
```

Move into the project directory:

```bash
cd RINAVI
```

The `main` branch contains the current integrated development work.

## 4. Setting Up the Development Environment

RINAVI provides a bootstrap script that installs the required backend and frontend dependencies and prepares the local database.

From the repository root, run:

```bash
scripts/bootstrap.sh
```

The script performs the following tasks:

1. Creates a Python virtual environment for the backend.
2. Installs the backend dependencies from the repository's locked requirements.
3. Installs the backend package in editable mode.
4. Applies the database migrations.
5. Installs the frontend dependencies.

Once setup is complete, run the local quality checks:

```bash
scripts/check.sh
```

This verifies the main backend and frontend development checks.

## 5. Running RINAVI Locally

RINAVI provides a development script that starts the backend and frontend together.

Run:

```bash
scripts/dev.sh
```

The application becomes available at:

- **Web application:** http://localhost:3000/
- **Backend API:** http://localhost:8000/
- **API documentation:** http://localhost:8000/docs

The development script enables the development sign-in route so contributors can test the application locally without configuring passkeys.

**Security note:** Development sign-in is an authentication bypass intended only for local development. It must not be enabled in a production or pilot deployment.

To stop both development servers, use `Ctrl + C`.

## 6. Understanding the Repository Structure

The repository is organized into several major directories.

### `apps/web/`

Contains the Next.js frontend application.

The frontend is built with React and TypeScript. It provides the citizen-facing interface and communicates with the backend through API requests.

### `backend/`

Contains the Python FastAPI backend.

Important areas include:

- `app/modules/` — Domain modules such as identity, consent, vault, documents, profile, catalog, applications, locker, and audit.
- `app/core/` — Shared configuration and application infrastructure.
- `tests/` — Backend unit, integration, and security tests.

### `catalog/`

Contains version-controlled government-service definitions, including service packs, requirements, and form templates.

### `infra/compose/`

Contains Docker Compose configurations for the local demonstration environment and the separate pilot configuration.

### `docs/`

Contains project documentation, architecture decisions, compliance material, evaluation records, planning documents, and the static UI demonstration.

### `scripts/`

Contains development, setup, validation, migration-support, and maintenance scripts.

For a broader understanding of the system's components, see the [System Architecture](https://github.com/abhinavtie2008/RINAVI/wiki/System-Architecture) page.

## 7. Testing and Quality Checks

Testing is an important part of the RINAVI development workflow.

The recommended local quality gate is:

```bash
scripts/check.sh
```

It covers the principal checks from the CI backend, PostgreSQL, and web jobs.

These include:

- Dependency security audits.
- Python linting with Ruff.
- Python type checking with Pyright.
- Backend tests against SQLite.
- Backend tests against PostgreSQL, including migration checks.
- Frontend linting with ESLint.
- TypeScript checks.
- Frontend tests with Vitest.
- Frontend production build.

The local script does not replace every CI job. Docker image checks and end-to-end browser tests run through CI.

A successful local check should therefore not be described as proof that every CI job has passed.

### Running focused tests

For backend tests:

```bash
cd backend
pytest
```

For frontend tests:

```bash
cd apps/web
npm run test
```

For frontend linting:

```bash
npm run lint
```

For a frontend production build:

```bash
npm run build
```

For browser end-to-end tests:

```bash
npm run test:e2e
```

Run focused tests while developing, then run the full local quality gate before opening a pull request.

## 8. Working with the Static Demonstration

RINAVI also contains a browser-only static demonstration under `docs/`.

To run it locally:

```bash
python3 -m http.server -d docs 8000
```

Then open:

http://localhost:8000/

The backend development server also uses port 8000, so stop it first or choose another port for the static demonstration.

The static demonstration is a separate browser-only implementation of the citizen workflow. It has no backend, and information entered into it stays in the browser's local storage.

Use synthetic data only. The static demonstration is not the production application; the actual web application lives in `apps/web/`.

When changing service-pack fields or extraction rules, make sure the static demonstration stays in sync with the backend and catalog.

Run:

```bash
node scripts/check_demo_sync.mjs
```

The same synchronization check is also included in the project's quality checks and CI.

## 9. Contribution Workflow

Contributions should follow a focused and reviewable workflow.

### Step 1: Find or Create an Issue

For work beyond a small fix, start with a GitHub issue.

Describe the problem, expected behaviour, and proposed change. Use the available issue templates where appropriate.

### Step 2: Create a Branch

Start from an up-to-date `main` branch and create a focused branch.

Use a descriptive name with an appropriate prefix:

```text
feat/       New functionality
fix/        Bug fixes
docs/       Documentation changes
chore/      Maintenance work
ci/         CI and automation changes
test/       Test-related changes
```

For example:

```bash
git checkout main
git pull origin main
git checkout -b fix/document-upload-errors
```

### Step 3: Make the Change

Keep each branch focused on one logical change.

Follow the existing code structure and naming conventions. Add or update tests alongside the implementation.

A bug fix should include a regression test that fails without the fix.

### Step 4: Run the Quality Gate

Before opening a pull request, run:

```bash
scripts/check.sh
```

If a check cannot be run, clearly explain which step was skipped and why.

### Step 5: Update Documentation

Update any documentation affected by the change.

Depending on the work, this may include:

- `README.md`
- Architecture Decision Records.
- Compliance documentation.
- The pilot runbook.
- Product feature status.
- `CHANGELOG.md`

Changes that affect what users, operators, or reviewers experience should be recorded under the Unreleased section of the changelog.

### Step 6: Open a Pull Request

Push your branch:

```bash
git push -u origin your-branch-name
```

Open a pull request against `main`.

Complete the pull request template and include:

- What changed and why.
- The related issue.
- Tests and commands executed.
- Security and privacy considerations.
- Rollback instructions.

RINAVI uses squash merges. Required CI checks and code-owner approval must be satisfied before a pull request can be merged.

## 10. Important Development Rules

RINAVI has several non-negotiable product and development boundaries.

**Synthetic data only**

Never include real citizen documents, Aadhaar numbers, portal credentials, OTPs, production keys, or private personal information in source code, tests, issues, pull requests, screenshots, or CI logs.

**Assist-only functionality**

RINAVI prepares and explains applications. It must not submit applications, log in to government portals, handle OTPs or CAPTCHAs, scrape portal content, or automate official submission.

**Purpose-specific consent**

Features that access or process citizen data must enforce the appropriate consent before performing the protected operation. Erasure must remain possible after consent withdrawal.

**Privacy-conscious logging**

Document contents and personal information must not be exposed through application logs or audit events.

**Honest feature representation**

Do not describe planned functionality as implemented. Refer to the [Feature Status](https://github.com/abhinavtie2008/RINAVI/blob/main/docs/product/feature-status.md) document for the current implementation status.

**No public deployment before approval**

Do not make the application internet-reachable until the applicable legal, privacy, and security gates have been cleared.

## 11. Definition of Done

A contribution is considered ready to merge when:

1. The change has a clear purpose and is documented in the pull request.
2. Tests cover the new behaviour.
3. The local quality gate passes, or any skipped step is explained.
4. Required CI checks pass.
5. No real personal data or secrets are included.
6. Relevant documentation is updated.
7. User-visible changes are recorded in the changelog.

Changes involving data, consent, portals, or database schemas have additional requirements. Refer to the repository's [Definition of Done](https://github.com/abhinavtie2008/RINAVI/blob/main/docs/development/definition-of-done.md) for the complete checklist.

## 12. Security Reporting

Please do not report security vulnerabilities through public GitHub issues.

Use the private reporting procedure described in the repository's [Security Policy](https://github.com/abhinavtie2008/RINAVI/blob/main/SECURITY.md).

Avoid publicly sharing sensitive vulnerability details before they have been assessed.

## 13. Useful Resources

- [RINAVI Repository](https://github.com/abhinavtie2008/RINAVI)
- [Project README](https://github.com/abhinavtie2008/RINAVI/blob/main/README.md)
- [Contributing Guidelines](https://github.com/abhinavtie2008/RINAVI/blob/main/CONTRIBUTING.md)
- [System Architecture](System-Architecture)
- [Module Registry](https://github.com/abhinavtie2008/RINAVI/blob/main/docs/product/modules.md)
- [Feature Status](https://github.com/abhinavtie2008/RINAVI/blob/main/docs/product/feature-status.md)
- [Definition of Done](https://github.com/abhinavtie2008/RINAVI/blob/main/docs/development/definition-of-done.md)
- [Security Policy](https://github.com/abhinavtie2008/RINAVI/blob/main/SECURITY.md)

Thank you for contributing to RINAVI. Every contribution should help make the project more reliable, transparent, secure, and useful for citizens.