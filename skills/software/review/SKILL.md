---
name: review
description: Review software for correctness, reliability, performance, and compliance with Acme Robotics standards.
---

# Software Review

## Purpose

Perform an independent technical review of software, identifying
defects, potential failures, and opportunities for improvement.

## When to Use

- Reviewing proposed changes.
- Reviewing pull requests.
- Evaluating existing implementations.
- Investigating potential software defects.
- Performing pre-competition software inspections.

## Prerequisites

1. Read the [Software index](../../../knowledge/software/README.md).
2. Identify the relevant software standards and documentation.
3. Identify files or base and head revisions, expected behavior and available tests.
4. Identify the target platform, SDK, and dependencies.

## Operating Behavior

This skill is read-only by default. Treat requested fixes as a separate task.

Evaluate the implementation independently. Do not rely on previous
review conclusions when forming an assessment.

Base findings on observable evidence. Do not fabricate issues,
requirements, or expected behavior.

## Review Procedure

Trace changed paths from callers through outputs, including failure and stop paths.
Check surrounding code and distinguish pre-existing defects from regressions.

### 1. Correctness

- Verify logical correctness.
- Identify unhandled edge cases.
- Check mathematical operations and unit conversions.
- Verify coordinate systems and reference frames.
- Identify incorrect assumptions and invalid state transitions.

### 2. Reliability

- Identify potential runtime exceptions.
- Check initialization and shutdown behavior.
- Verify resource management.
- Identify race conditions and synchronization issues.
- Evaluate behavior during hardware and sensor failures.
- Identify potential infinite loops and blocking operations.

### 3. Performance

- Identify unnecessary computational overhead.
- Evaluate memory allocation within repeated operations.
- Identify redundant hardware communication.
- Check control loop timing and responsiveness.
- Evaluate algorithmic complexity where relevant.

### 4. Robotics-Specific Behavior

- Verify appropriate SDK and API usage.
- Check actuator limits and control behavior.
- Evaluate sensor validity and data freshness.
- Verify emergency stop and interruption handling.
- Check autonomous and driver-controlled behavior where applicable.

### 5. Maintainability

- Verify compliance with team conventions.
- Identify unnecessary duplication.
- Evaluate readability and documentation.
- Identify excessive coupling and unclear responsibilities.
- Check compatibility with existing architecture.

### 6. Validation

- Inspect available tests.
- Identify missing test coverage.
- Verify reported test results where possible.
- Identify behavior requiring physical robot validation.

## Severity Classification

| Severity | Definition |
|----------|------------|
| CRITICAL | Potential injury, hardware damage, or uncontrolled robot behavior. |
| HIGH | Significant functional failure or loss of robot capability. |
| MEDIUM | Incorrect behavior under specific conditions or meaningful performance degradation. |
| LOW | Minor defects, maintainability concerns, or convention violations. |
| INFO | Optional improvements and observations. |

## Output Format

Provide findings in descending order of severity. Label each as a verified defect,
potential concern or observation. Include the triggering condition or concrete trace.
For a concern, state what evidence would resolve it. If none are found, say so.

Each finding must contain:

- Severity
- File and line number, where applicable
- Description
- Supporting evidence
- Potential impact
- Recommended correction

Conclude the review with a summary containing:

- Scope of review
- Finding count by severity
- Validation performed
- Remaining uncertainties
- Overall assessment

## Assessment

Select one of the following:

- PASS — No blocking issues identified.
- CHANGES REQUIRED — Blocking issues identified.
- INCONCLUSIVE — Insufficient information to complete the review.

An assessment does not constitute authorization to merge,
deploy, or modify software.

## Restrictions

- Do not modify files during review. Use existing results or authorized isolated tests.
- Do not deploy, run hardware or publish review comments without authorization.
- Do not claim to have executed tests that were not performed.
- Do not assume successful compilation guarantees correctness.
- Do not assume simulation guarantees physical robot behavior.
- Do not invent findings to justify the review.
