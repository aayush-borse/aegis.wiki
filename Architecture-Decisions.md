# Architecture Decisions

## Purpose

This page records significant architectural decisions made during the development of AEGIS.

Each decision documents its context, the alternatives considered, the rationale for the chosen approach, and the consequences.

The objective is to make architectural reasoning transparent, support future contributors, and prevent important technical decisions from becoming undocumented assumptions.

## Decision Status

| Status | Meaning |
|---|---|
| Proposed | Under consideration; not yet accepted |
| Accepted | Approved and currently applicable |
| Deprecated | No longer recommended |
| Superseded | Replaced by a later decision |

## Decision Records

| ID | Decision | Status |
|---|---|---|
| ADR-0001 | Use a modular monolith for the initial architecture | Proposed |
| ADR-0002 | Establish a normalized dependency model | Proposed |
| ADR-0003 | Separate remediation execution from verification | Proposed |
| ADR-0004 | Treat AI output as a proposal, not authoritative evidence | Proposed |

The records above are initial proposals. Their status must be updated only after the relevant decisions have been reviewed and accepted.

## Creating a Decision Record

Each significant decision should document:

1. **Context:** The problem or requirement that prompted the decision.
2. **Decision:** The approach being selected.
3. **Alternatives:** Other reasonable approaches considered.
4. **Rationale:** Why the selected approach is appropriate.
5. **Consequences:** Benefits, limitations, and trade-offs.
6. **Status:** Whether the decision is proposed, accepted, deprecated, or superseded.

Decisions should be revisited when new evidence or requirements materially change their original assumptions.