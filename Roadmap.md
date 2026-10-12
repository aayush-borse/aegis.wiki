# Roadmap

## 1. Purpose

This roadmap describes the intended evolution of AEGIS from its initial dependency-discovery functionality into an evidence-driven dependency remediation system.

Milestones may be reordered or revised as technical constraints, research, and implementation results become clearer.

A milestone is complete only when its implementation and relevant validation criteria have been satisfied.

## 2. Status Definitions

| Status | Meaning |
|---|---|
| Implemented | Functionality exists and has been validated to the stated extent |
| In Progress | Implementation is actively underway |
| Next | The immediate planned development focus |
| Planned | Intended work that has not yet been implemented |
| Future Scope | A longer-term capability requiring further investigation |

These labels should reflect repository evidence rather than aspirations.

## 3. Phase I — Project Foundation

**Objective:** Establish a maintainable development environment and a testable codebase.

Scope:

- Python package structure.
- Project metadata.
- Development tooling.
- Test configuration.
- Git repository setup.
- Initial documentation.

**Status:** Established.

### Completion criteria

- Project imports successfully.
- Development tools are configured.
- Tests can be executed locally.
- Repository structure is documented.

## 4. Phase II — Dependency Manifest Discovery

**Objective:** Identify supported dependency manifests in a target project.

Scope:

- Accept a project path.
- Validate that the path exists and is a directory.
- Discover supported root-level manifest filenames.
- Return results in a deterministic order.
- Avoid modifying discovered files.
- Test valid and invalid input cases.

**Status:** Implemented.

Initial supported filenames:

- `requirements.txt`
- `pyproject.toml`

### Completion criteria

- Supported files are discovered correctly.
- Missing directories produce explicit errors.
- File paths are not mistaken for project directories.
- Projects without supported manifests return an empty result.
- Discovery does not modify project files.

## 5. Phase III — Manifest Parsing

**Objective:** Convert manifest contents into structured dependency declarations.

Scope:

- Parse supported declaration formats.
- Normalize package names where appropriate.
- Represent version constraints explicitly.
- Handle comments and blank lines correctly.
- Identify unsupported or malformed declarations.
- Preserve manifest provenance.

### Completion criteria

- Supported syntax is parsed predictably.
- Invalid declarations produce understandable outcomes.
- Tests cover representative syntax and edge cases.
- Parsing does not silently invent dependency information.

**Status:** Next.

## 6. Phase IV — Dependency Model and Resolution

**Objective:** Establish a consistent representation of dependencies and investigate their relationships.

Scope:

- Define dependency data structures.
- Distinguish declarations from resolved versions.
- Represent relevant constraints and environment markers.
- Investigate transitive dependency relationships.
- Detect conflicting or unsatisfied constraints where supported.

### Completion criteria

- Dependency information has a documented schema.
- Resolution results distinguish known facts from unresolved information.
- Conflicts can be represented and reported.
- Tests cover expected resolution behavior.

**Status:** Planned.

## 7. Phase V — Vulnerability Intelligence

**Objective:** Determine whether modeled dependencies may be affected by known vulnerabilities.

Scope:

- Select appropriate vulnerability data sources.
- Associate package identities and versions with vulnerability records.
- Preserve vulnerability identifiers and source information.
- Account for affected-version ranges.
- Represent incomplete or uncertain matches.

### Completion criteria

- Vulnerability matching behavior is documented.
- Data provenance is retained.
- Affected-version conditions are evaluated correctly for supported cases.
- Unknown results are not reported as confirmed safe.

**Status:** Planned.

## 8. Phase VI — Remediation Planning

**Objective:** Identify and evaluate candidate remediation strategies.

Scope:

- Generate candidate dependency versions.
- Check candidate constraints.
- Consider known compatibility requirements.
- Distinguish security eligibility from compatibility confidence.
- Explain why candidates are selected or rejected.

### Completion criteria

- Candidate selection follows documented rules.
- Rejected candidates have explainable reasons.
- Security status and compatibility status remain distinct.
- Recommendations do not claim verification prematurely.

**Status:** Planned.

## 9. Phase VII — Controlled Execution

**Objective:** Evaluate remediation candidates without unnecessarily risking the original project or host environment.

Scope:

- Establish execution boundaries.
- Prepare isolated working environments.
- Apply proposed dependency changes.
- Run explicitly permitted commands.
- Enforce appropriate time and resource limits.
- Handle failures and clean up temporary resources.

### Completion criteria

- Execution boundaries are documented.
- The original project is protected against unintended modifications.
- Failures are recorded accurately.
- Cleanup behavior is tested.
- Security limitations are explicit.

**Status:** Planned.

## 10. Phase VIII — Verification and Evidence

**Objective:** Produce an evidence-based assessment of proposed remediation outcomes.

Scope:

- Dependency consistency checks.
- Installation checks.
- Application test execution.
- Relevant security checks.
- Structured result collection.
- Evidence-backed reporting.

### Completion criteria

- Different verification dimensions are reported independently.
- Skipped checks are distinguishable from passed checks.
- Failed and inconclusive results remain visible.
- Reports describe the checks actually performed.
- Conclusions do not exceed the available evidence.

**Status:** Planned.

## 11. Phase IX — AI-Assisted Investigation

**Objective:** Use AI to assist investigation without replacing deterministic validation.

Potential capabilities:

- Explain dependency conflicts.
- Summarize vulnerability information.
- Suggest candidate remediation strategies.
- Assist with failure diagnosis.
- Produce human-readable explanations of evidence.

### Completion criteria

- AI output is clearly identified.
- Important claims can be independently checked.
- Generated commands are subject to safety controls.
- AI failures do not silently invalidate deterministic results.
- Evaluation includes appropriate quality and reliability measures.

**Status:** Future scope.

## 12. Phase X — Ecosystem and Setup Expansion

**Objective:** Reuse the system's core components to support additional ecosystems and related development-environment workflows.

Potential capabilities:

- Additional package managers and manifest formats.
- Automated dependency and environment setup.
- Installation and configuration failure diagnosis.
- Broader compatibility checks.

### Completion criteria

Each extension must have:

- Explicit ecosystem-specific requirements.
- Defined input and output contracts.
- Relevant tests.
- Documented limitations.
- A clear relationship to the core AEGIS mission.

**Status:** Future scope.

## 13. Evaluation and Research

As AEGIS develops, evaluate its effectiveness against representative dependency remediation scenarios.

Potential evaluation dimensions:

- Manifest parsing correctness.
- Dependency resolution correctness.
- Vulnerability matching accuracy.
- Remediation candidate feasibility.
- Verification completeness.
- Reproducibility.
- Execution safety.
- Runtime and resource consumption.
- False-positive and false-negative behavior.

Comparisons with existing tools should use documented scenarios and transparent evaluation criteria.

## 14. Roadmap Governance

The roadmap is a planning document, not a guarantee of delivery dates.

Milestones may be adjusted based on:

- Implementation complexity.
- Security considerations.
- Research findings.
- Test results.
- Ecosystem-specific limitations.
- New technical evidence.

The guiding priority is to establish a reliable foundation before adding more complex capabilities.