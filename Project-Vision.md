# Project Vision

## 1. Purpose

AEGIS aims to improve the reliability and transparency of software dependency remediation.

Modern applications depend on external packages, libraries, and transitive dependencies. Vulnerabilities in these components can expose applications to security risks, while poorly evaluated updates can introduce compatibility failures or operational regressions.

AEGIS is intended to help developers move from identifying a dependency problem to evaluating a proposed solution through a structured, evidence-driven workflow.

## 2. Problem Statement

Dependency security workflows commonly involve several distinct activities:

1. Identifying dependencies used by a project.
2. Determining whether any dependencies are affected by known vulnerabilities.
3. Finding suitable replacement versions or remediation strategies.
4. Applying the proposed changes.
5. Checking whether the application continues to behave correctly.
6. Evaluating whether the original security concern has been addressed.
7. Recording the results for review.

These activities can involve separate tools and manual decisions.

A dependency update that installs successfully may still break application behavior. A test suite may pass without covering the affected functionality. A version change may also fail to resolve the vulnerability if the selected version remains affected or the dependency constraint prevents the intended upgrade.

AEGIS seeks to connect these activities into a more structured remediation process.

## 3. Vision

Build an evidence-driven dependency security system that helps developers understand dependency risks, evaluate remediation options, and make informed decisions using reproducible verification results.

The system should support human judgment rather than conceal uncertainty behind a single success indicator.

## 4. Objectives

### 4.1 Dependency Intelligence

Discover supported dependency manifests and transform dependency declarations into a consistent internal representation.

### 4.2 Vulnerability Investigation

Use appropriate vulnerability information to investigate potentially affected dependencies.

### 4.3 Remediation Planning

Identify possible remediation candidates and evaluate their suitability against dependency constraints and available compatibility evidence.

### 4.4 Controlled Execution

Evaluate proposed changes in appropriately isolated environments, reducing the risk of modifying the user's original project.

### 4.5 Outcome Verification

Evaluate remediation using explicit checks rather than assuming that successful installation means successful remediation.

### 4.6 Evidence and Reporting

Record what was evaluated, which checks ran, what they demonstrated, and what limitations remain.

### 4.7 Extensibility

Design reusable components that can eventually support additional package ecosystems, environment setup, failure diagnosis, and AI-assisted analysis.

## 5. Intended Users

The initial intended users include:

- Developers maintaining applications with external dependencies.
- Engineers investigating dependency vulnerabilities.
- Contributors evaluating dependency updates.
- Security-minded developers seeking clearer remediation evidence.
- Researchers exploring automated dependency remediation workflows.

These are intended audiences, not claims about an existing user base.

## 6. Scope

### In scope

- Dependency manifest discovery.
- Dependency parsing and normalization.
- Dependency relationship analysis.
- Vulnerability investigation.
- Remediation candidate evaluation.
- Controlled execution of proposed changes.
- Verification and evidence reporting.
- AI-assisted investigation as a future extension.

### Out of scope for the initial implementation

- Replacing package managers.
- Guaranteeing that all vulnerabilities can be eliminated automatically.
- Automatically merging or deploying every proposed remediation.
- Treating AI-generated explanations as authoritative evidence.
- Claiming complete security solely because tests pass.
- Supporting every package ecosystem from the beginning.

The scope may evolve as the project develops, but extensions should reinforce the central remediation mission.

## 7. Success Criteria

AEGIS should progressively demonstrate the following:

1. Correctly identify supported dependency manifests.
2. Parse supported declarations predictably.
3. Represent dependency information consistently.
4. Explain why a dependency is considered potentially vulnerable.
5. Identify plausible remediation candidates.
6. Evaluate candidates against explicit constraints.
7. Execute supported checks in a controlled environment.
8. Report passed, failed, skipped, and inconclusive checks accurately.
9. Preserve sufficient evidence for human review.
10. Make limitations visible instead of overstating confidence.

Each criterion requires implementation and testing before it can be considered achieved.

## 8. Design Principles

- Deterministic behavior wherever practical.
- Explicit component boundaries.
- Testable contracts.
- Reproducible evaluation.
- Least privilege during execution.
- Clear separation between observations and conclusions.
- Human review for consequential actions.
- Transparent limitations.

## 9. Long-Term Direction

The long-term direction is a unified system for investigating dependency risks and evaluating changes to software environments.

Automated setup, installation-failure diagnosis, and AI-assisted analysis may reuse shared discovery, execution, and reporting components.

These capabilities should remain integrated with the dependency security mission rather than turning AEGIS into an unrelated collection of development utilities.

## 10. Guiding Principle

AEGIS should help answer four questions:

- What is the problem?
- What change is being proposed?
- What evidence supports the proposed outcome?
- What remains unverified?