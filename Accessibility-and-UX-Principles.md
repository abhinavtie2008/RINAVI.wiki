# Accessibility & UX Principles

## Overview

RINAVI is designed to make government-service application preparation easier to understand and navigate.

Its interface should be accessible, predictable and usable by people with different levels of digital experience.

Accessibility is not treated as a final visual improvement. It is a core product requirement that influences how information is presented, how interactions work and how errors are communicated.

## Core UX Principles

### 1. Simplicity First

Government procedures can be complicated. RINAVI should reduce unnecessary complexity rather than introduce another layer of it.

- Use clear, everyday language.
- Avoid unnecessary technical terminology.
- Break complicated processes into understandable steps.
- Present relevant information when the citizen needs it.
- Avoid overwhelming users with too many actions at once.

### 2. Transparency and User Control

Citizens should always understand what RINAVI is doing.

- Explain why information or documents are requested.
- Make document-processing and extraction results visible.
- Allow citizens to review and correct extracted information.
- Clearly identify missing or uncertain information.
- Never perform consequential actions without the required user approval.
- Make consent choices and their effects understandable.

RINAVI assists citizens; it does not make final decisions on their behalf.

### 3. Consistent Interaction

Similar actions should behave consistently across the application.

- Use predictable navigation and page layouts.
- Keep buttons and controls clearly labelled.
- Provide understandable confirmation and error states.
- Avoid unexpected navigation or destructive actions.
- Preserve user-entered information during recoverable failures wherever possible.

### 4. Clear Feedback

Every important user action should have an understandable response.

Examples include:

- Upload started.
- Document processing.
- Extraction completed.
- Manual review required.
- Upload or processing failed.
- Application draft saved.
- Packet prepared successfully.

Loading states, errors and success messages should never imply that an action succeeded when it did not.

## Accessibility Standards

RINAVI aims to follow WCAG 2.2 Level AA principles across its primary application journeys.

The interface should support:

- Keyboard navigation without requiring a mouse.
- Visible keyboard focus.
- Meaningful labels for form controls.
- Semantic headings and page structure.
- Screen-reader-compatible status and error messages.
- Sufficient text and interface contrast.
- Responsive reflow at narrow screen widths.
- Adequate interactive target sizes.
- Text resizing and long-content handling.

Colour alone must never communicate an important status or requirement.

Accessibility checks should combine automated tools with manual testing using keyboards and assistive technologies.

## Responsive Design

RINAVI should remain usable across desktop, tablet and mobile screen sizes.

The interface should:

- Adapt layouts to smaller screens.
- Avoid horizontal scrolling for ordinary application content.
- Keep essential actions accessible.
- Display long values and document information without breaking the layout.
- Preserve readable typography and usable controls.

Mobile usability should be evaluated through actual task journeys rather than appearance alone.

## Low-Bandwidth and Failure-Aware Design

Citizens may use RINAVI through unreliable or slow internet connections.

The application should therefore:

- Avoid unnecessary network requests.
- Clearly communicate when an operation is taking longer than expected.
- Handle timeouts and interrupted requests gracefully.
- Provide retry options where safe.
- Avoid losing previously saved information during recoverable failures.
- Never show an indefinite loading state without explanation.

A network failure should not leave the citizen uncertain about whether an operation succeeded.

## Document and Form Experience

Document upload and application preparation are central to RINAVI.

Their interfaces should make it easy to understand:

- Which document formats are supported.
- What information was successfully extracted.
- Which values require confirmation or correction.
- Which documents or fields are missing.
- Why a particular validation issue occurred.
- What the citizen should do next.

Unsupported functionality, including image OCR where it is not implemented, must be clearly disclosed.

The application must distinguish preparation from submission to an official government portal.

## Trust and Responsible Communication

RINAVI must not create false confidence.

The interface should never:

- Guarantee eligibility or application approval.
- Guarantee government processing times.
- Present uncertain requirements as verified facts.
- Suggest that an application has been submitted when only a packet was prepared.
- Imply government affiliation or endorsement.

Citizens should retain control over their documents, information, consent and final application decisions.

## Testing and Continuous Improvement

UX and accessibility improvements should be validated through:

- Automated accessibility checks.
- Keyboard-only navigation.
- Screen-reader testing.
- Mobile viewport and reflow testing.
- Long-text and text-spacing checks.
- Slow-network, timeout and recovery scenarios.
- Synthetic end-to-end citizen journeys.
- Documented usability findings.

Problems discovered during testing should be recorded, prioritized and addressed through focused changes.

## Current Status

RINAVI already has automated accessibility checks, keyboard journey coverage, mobile reflow testing, offline/error-recovery testing and an NVDA manual assessment.

The VoiceOver assessment remains an outstanding exception because macOS hardware is not currently available.

These results do not constitute a claim of complete WCAG 2.2 AA conformance. Progress and outstanding limitations are recorded in the project's Accessibility Audit.

## Guiding Principle

**A citizen should never need to understand how RINAVI works internally to use it confidently. Every screen, action and message should help them understand what is happening and what they should do next.**