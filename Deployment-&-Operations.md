# Deployment & Operations

## Overview

RINAVI is designed to evolve from a locally operated application into a remotely accessible citizen-services platform.

**Phase A, the first controlled pilot, is local-only:** one operator-controlled machine, no internet-facing deployment and no remote participants. Nothing described below as a later stage is configured, built or tested.

Its deployment strategy prioritises data protection, controlled access, operational reliability, and gradual infrastructure expansion. Each deployment stage has its own security and readiness requirements.

## Deployment Environments

RINAVI currently distinguishes between three deployment environments:

### 1. Local Development

The local development environment is used for application development, debugging, and automated testing.

It allows developers to run the frontend and backend independently while using local development databases and test data.

This environment is intended exclusively for development activities and must not be treated as a production deployment.

### 2. Docker Demo Environment

RINAVI provides a Docker Compose environment containing the frontend, backend, PostgreSQL database, and Redis service.

It allows the complete application to be demonstrated locally through a single containerised setup.

The demo environment:
- Runs services with local-only network bindings.
- Uses development authentication settings.
- Stores uploaded files on local disk.
- Is intended for disposable demonstration data.
- Must use synthetic documents and information.

It is not suitable for real citizen documents or public deployment.

### 3. Pilot Environment

A separate pilot deployment configuration has been prepared to establish a more controlled operating environment.

The prepared configuration includes:
- Production-mode application settings.
- Single-use pilot invitations instead of development sign-in.
- HTTPS-compatible authentication and secure session cookies.
- Document-blob encryption (the configuration requires a storage key file).
- PostgreSQL and Redis services.
- Restricted service exposure and separated storage volumes.

**Status: Prepared, not deployed.**

The pilot configuration is not permission to expose RINAVI to the internet. Hosting and pilot activation remain subject to the required legal, privacy, security, and operational readiness gates.

## Deployment Strategy

RINAVI follows a gradual hosting strategy rather than moving directly to a publicly accessible platform.

The direction of travel, which is a plan and not a commitment, is:

1. **Local operation:** Development, testing, demonstrations and the Phase A pilot remain on locally controlled infrastructure.
2. **A possible supervised remote arrangement:** How remote participants might one day be supported has not been settled. An earlier planning direction (recorded in ADR-0004) considered a tunnel-based arrangement; it is not configured, built or tested and is not part of Phase A.
3. **Always-on infrastructure:** An appropriately secured cloud-hosted environment may be considered after any earlier remote stage has been evaluated.
4. **Platform expansion:** Paid infrastructure or managed services may be considered as RINAVI grows and its data-processing responsibilities evolve.

Each stage requires its own infrastructure and compliance assessment, and legal and privacy sign-off, before activation.

## Infrastructure Components

RINAVI's deployment architecture uses the following components:

- **Frontend:** Next.js application providing the citizen-facing interface.
- **Backend:** FastAPI application handling business logic and API requests.
- **Database:** PostgreSQL for the containerised and planned hosted environments.
- **Document storage:** Dedicated local storage volumes with encryption support.
- **Redis:** Available for shared rate-limit storage and supporting infrastructure requirements.
- **Reverse proxy:** A prepared Caddy-based configuration for a future hosted environment.
- **Containerisation:** Docker and Docker Compose for consistent application environments.

The infrastructure is designed to keep the application, database, and document storage logically separated.

## Operational Principles

RINAVI follows a set of operational principles intended to protect citizen information and maintain reliable service behaviour.

### Data Protection

- Document storage must use the required encryption configuration outside development.
- Secrets and encryption keys must remain outside the source repository.
- Database and document-storage backups must be handled together.
- Real citizen data must not be introduced into development or synthetic demonstration environments.

### Access Control

- Development sign-in must remain restricted to development environments.
- Pilot access must use the designated controlled authentication mechanism.
- Production environments must use secure cookies and HTTPS-compatible authentication.
- Services and databases must not be exposed unnecessarily.

### Reliability

- Application health checks are used to verify service availability.
- Database migrations must be applied and validated.
- Deployment changes must pass the relevant automated quality checks.
- Backup and restore procedures must be verified rather than assumed to work.

### Maintenance

Operational changes should be documented and reviewed. Configuration, database, storage, and security changes must not silently weaken the established deployment boundaries.

## Pilot Readiness

Before a supervised pilot can begin, the required readiness conditions must be satisfied.

These include:
- Completion of the required legal and privacy review.
- Verification of the production authentication configuration.
- Verification of the pilot environment on the machine that will actually run it (for Phase A, the operator's local machine).
- A decision on whether document encryption is used for Phase A, and validation of encryption and key custody if it is.
- Successful account-wipe and backup/restore procedures on that machine.
- A run of the read-only restricted-values scanner against the pilot database, with any flagged result decided separately by the owner.
- Confirmation of the participant-support and incident-handling arrangements.

The pilot is intended to validate usability and trust using synthetic specimen documents. It is not a public launch or a real-document processing service.

## Future Infrastructure Direction

As RINAVI develops, its infrastructure may evolve to support:
- Greater availability and reliability.
- More scalable document-processing workloads.
- Stronger operational monitoring and recovery.
- Additional service modules and integrations.
- A broader nationwide user base.

Any move towards managed infrastructure or additional data processors will require a separate review of the associated privacy, security, and operational responsibilities.

## Important Deployment Boundary

RINAVI is currently a pre-release project. The local application and demonstration environments must not be confused with an authorised public service.

The pilot deployment configuration and reverse-proxy infrastructure are prepared in the repository, but they are not deployed.

RINAVI must not be represented as a government-operated, government-approved, or publicly launched service.