# Architecture Overview

## 1. Purpose

This document describes the architectural direction of AEGIS, the responsibilities of its major components, and the intended flow of information through the system.

The architecture is expected to evolve as implementation requirements become clearer.

## 2. Architectural Approach

AEGIS begins as a Python-based modular application.

The initial approach favors clearly separated components within one codebase rather than introducing distributed services before there is a demonstrated need.

This allows individual components to be developed and tested independently while keeping the initial system straightforward to run and debug.

### Architectural principles

- Separation of concerns.
- Explicit data contracts.
- Deterministic core behavior.
- Testability.
- Reproducibility.
- Safe execution.
- Evidence-based reporting.
- Incremental extensibility.

## 3. High-Level System Flow

The intended remediation workflow is:

1. Discover the target project and its supported manifests.
2. Parse dependency declarations.
3. Normalize dependency information.
4. Resolve or investigate dependency relationships.
5. Identify potentially vulnerable dependencies.
6. Generate remediation candidates.
7. Evaluate candidate feasibility.
8. Execute selected checks in a controlled environment.
9. Verify relevant outcomes.
10. Produce a report containing results and evidence.

Each stage should consume well-defined inputs and produce explicit outputs.

Failure or uncertainty in one stage should not be silently represented as success in a later stage.

## 4. Component Responsibilities

### 4.1 Project Discovery

**Responsibility:** Identify supported dependency manifests in the target project.

Initial supported filenames:

- `requirements.txt`
- `pyproject.toml`

The discovery component should validate the supplied project path and return manifest paths in a deterministic order.

Discovery should be read-only.

**Current status:** Implemented for the supported root-level manifest filenames.

### 4.2 Manifest Parsing

**Responsibility:** Convert supported manifest contents into structured dependency declarations.

The parser should distinguish supported declarations from unsupported or invalid syntax.

Parsing should not silently invent missing dependency information.

**Current status:** Planned next milestone.

### 4.3 Dependency Model

**Responsibility:** Provide a consistent representation of dependency information.

Potential fields may include:

- Package name.
- Declared version or constraint.
- Source manifest.
- Direct or transitive classification, when known.
- Resolution information, when available.
- Relevant markers or environment constraints.

The final model should be based on actual ecosystem requirements rather than assumptions.

**Current status:** Planned.

### 4.4 Dependency Resolution and Relationship Analysis

**Responsibility:** Investigate dependency relationships and determine which package versions are compatible with the relevant constraints.

This component must distinguish declared constraints from successfully resolved versions.

**Current status:** Planned.

### 4.5 Vulnerability Analysis

**Responsibility:** Associate dependency information with relevant vulnerability data.

The component should preserve the source of vulnerability information and the conditions under which a dependency is considered affected.

A package name alone is insufficient to establish that a specific installed version is vulnerable.

**Current status:** Planned.

### 4.6 Remediation Planning

**Responsibility:** Generate and evaluate possible remediation candidates.

Evaluation may consider:

- Vulnerability status.
- Version constraints.
- Dependency compatibility.
- Availability of candidate releases.
- Potential breaking changes.
- Available verification evidence.

A candidate should not be presented as safe solely because it is newer.

**Current status:** Planned.

### 4.7 Controlled Execution

**Responsibility:** Evaluate proposed changes in a controlled environment.

The execution design must address:

- Isolation.
- Filesystem boundaries.
- Network access.
- Resource limits.
- Process execution.
- Dependency installation.
- Cleanup.
- Failure handling.

**Current status:** Planned.

### 4.8 Verification

**Responsibility:** Evaluate whether a proposed change satisfies explicit criteria.

Verification may include installation checks, dependency consistency checks, automated tests, and relevant security checks.

These checks answer different questions and must be reported independently.

**Current status:** Planned.

### 4.9 Evidence and Reporting

**Responsibility:** Produce a structured record of the evaluation.

Reports should distinguish:

- Checks that passed.
- Checks that failed.
- Checks that were skipped.
- Checks that could not be completed.
- Inconclusive results.
- Known limitations.

The reporting design should make it possible to trace conclusions back to the observations that support them.

**Current status:** Planned.

## 5. Data Flow

The intended flow is:

Project Directory
    |
    v
Manifest Discovery
    |
    v
Manifest Parsing
    |
    v
Normalized Dependency Model
    |
    v
Dependency Analysis
    |
    v
Vulnerability Investigation
    |
    v
Remediation Planning
    |
    v
Controlled Execution
    |
    v
Verification
    |
    v
Evidence and Report

This is a logical architecture, not a claim that the entire pipeline is currently implemented.

## 6. Error Handling

Components should fail explicitly when their required inputs are missing or invalid.

Where recovery is safe, errors should provide sufficient context for diagnosis.

The system should not:

- Treat malformed input as valid without justification.
- Treat a failed command as successful.
- Report an unexecuted check as passing.
- Hide uncertainty behind a single overall status.
- Continue destructive operations after a critical safety failure.

## 7. AI Integration

AI-assisted analysis is a planned extension.

AI may eventually help explain dependency conflicts, summarize vulnerability information, or propose remediation candidates.

However:

- AI-generated output should not be treated as proof.
- Important claims should be checked against authoritative data or executable validation.
- Proposed commands should be subject to execution controls.
- Verification outcomes should be based on actual observations.
- Uncertain results should remain explicitly uncertain.

The deterministic core should remain usable independently of AI services.

## 8. Architectural Evolution

The architecture should become more complex only when demonstrated requirements justify it.

The initial implementation does not require microservices, distributed queues, or a separate frontend.

Potential future additions should be evaluated against concrete needs such as execution isolation, ecosystem support, performance, and reproducibility.

## 9. Related Documentation

- [Project Vision](Project-Vision)
- [Development Guide](Development-Guide)
- [Roadmap](Roadmap)
- [Security and Threat Model](Security-and-Threat-Model)