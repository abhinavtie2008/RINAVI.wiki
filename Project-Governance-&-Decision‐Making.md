# Project Governance & Decision-Making

## Overview

RINAVI follows a structured approach to project governance to ensure that technical development, product decisions and operational responsibilities remain clear.

The objective is to maintain transparency, accountability and consistency as the project evolves, while protecting its Assist-only model and privacy-first principles.

## Governance Principles

### 1. Clear Ownership

Every significant project decision should have an accountable owner.

- Product direction and feature priorities are owner decisions.
- Technical implementation is handled through the engineering workflow.
- Security and privacy controls must be supported by documented technical evidence.
- Legal and regulatory judgments must be obtained from qualified professionals.
- Pilot operations must follow the approved operational procedures.

Responsibilities should not be assumed or transferred implicitly.

### 2. Evidence-Based Decisions

Important decisions should be supported by relevant evidence rather than assumptions.

Evidence may include:

- User research and documented findings.
- Technical feasibility assessments.
- Test results and CI reports.
- Security and privacy assessments.
- Official government sources.
- Qualified legal or regulatory advice.

Unverified assumptions must be identified as such and should not be presented as established project facts.

## Technical Decision Records

Significant architectural and technical decisions should be documented through Architecture Decision Records (ADRs).

An ADR should explain:

- The problem or decision being considered.
- Relevant constraints and context.
- The options evaluated.
- The selected approach and reasoning.
- Known consequences and trade-offs.
- Conditions that could require the decision to be revisited.

Existing decisions should not be silently replaced. When circumstances change, record the revised decision and its relationship to the earlier one.

## Feature Planning and Prioritization

New features and improvements should be evaluated against:

- Citizen benefit and practical usefulness.
- Alignment with RINAVI's product direction.
- Technical feasibility and maintenance cost.
- Privacy and security implications.
- Evidence supporting the proposed need.
- Dependencies and outstanding approval requirements.

Development should prioritize improvements to existing supported workflows before expanding into unrelated capabilities.

Planned features must remain clearly distinguished from implemented functionality.

## Development and Pull Request Workflow

Project changes should follow a reviewable development process.

1. Start from the latest relevant branch and check for existing work.
2. Create a dedicated branch for the change.
3. Keep each pull request focused on a clear objective.
4. Include relevant tests and documentation updates.
5. Run the required quality checks.
6. Review the change for security, privacy and product-boundary implications.
7. Merge through the repository's established review process.

Changes should not be considered complete merely because the code has been written. Relevant tests, documentation and acceptance criteria must also be satisfied.

## Compliance and Approval Boundaries

Technical completion does not automatically authorize a new operational activity.

Activities involving real citizen documents, hosted deployment, remote participant access, government integrations or portal interaction require their applicable reviews and approvals.

RINAVI's legal and privacy review processes must remain separate from ordinary engineering decisions.

A positive assessment for one defined project phase must not be interpreted as approval for future phases or expanded functionality.

## Change Management

Changes that affect important project boundaries should be explicitly documented.

Examples include:

- New data collection or storage behavior.
- Changes to consent or retention.
- Authentication and access-control changes.
- Hosting or infrastructure changes.
- External services or third-party processing.
- New government-service integrations.
- Changes to the Assist-only model.

Such changes should receive appropriate technical review, updated documentation and any required external assessment before they are introduced into the relevant operational scope.

## Documentation and Project Transparency

Project documentation should accurately distinguish between:

- **Built:** Implemented and supported by the application.
- **Partial:** Implemented with known limitations or outstanding verification.
- **Planned:** Approved as a future direction but not yet implemented.
- **Deferred:** Intentionally postponed.
- **Blocked:** Cannot proceed until a dependency, approval or decision is resolved.

Roadmaps, feature-status records, ADRs and readiness documents should be updated when meaningful project decisions or implementation statuses change.

Historical records should be preserved where they provide useful context.

## Risk and Issue Management

Project risks, technical limitations and unresolved questions should be recorded rather than concealed.

Each significant issue should identify its impact, available evidence, responsible owner, dependencies and appropriate next action.

A risk being documented or accepted for a limited phase does not mean it has disappeared or that the same risk is acceptable in a wider deployment.

## Current Governance Structure

RINAVI uses GitHub as its primary platform for source-code management, issue tracking, pull requests, development documentation and technical decision records.

Its governance process combines:

- Product ownership and prioritization.
- Engineering implementation and review.
- Automated quality checks.
- Documented architecture decisions.
- Security and privacy controls.
- Qualified external review where required.

## Guiding Principle

**Every important decision should have a clear owner, a defensible reason and a documented record. RINAVI should evolve through deliberate, reviewable decisions rather than undocumented changes.**