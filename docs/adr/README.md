# Architecture Decision Records

This directory contains Architecture Decision Records (ADRs) for `doom-contracts`.

ADRs capture important, durable decisions about how this repository is structured and how its contracts are modeled. They are intentionally narrower than the documents in `docs/architecture/` and more stable than working notes or schema-specific discussions.

## Purpose

Use ADRs to record decisions that are:

- hard to reverse later
- likely to affect multiple directories or repositories
- easy to forget the rationale for
- likely to be revisited or challenged in the future

Examples include:

- where the source of truth for contracts lives
- whether two concepts are intentionally modeled separately
- what normalization model is used for authorization requests
- whether engine-native models may be exposed directly as API contracts

## What belongs here

An ADR belongs here when the decision changes or constrains:

- repository-wide structure
- cross-directory modeling rules
- cross-repository contract ownership
- versioning policy
- compatibility expectations
- major semantic boundaries in the model

## What does not belong here

The following usually do **not** need ADRs:

- adding a single schema file
- routine field additions
- example payload changes
- fixture updates
- implementation choices that belong in another repository
- explanatory prose already covered by architecture or lifecycle docs

## Relationship to other docs

- `docs/architecture/` explains the intended system and contract boundaries
- `docs/lifecycle/` explains runtime flows across those boundaries
- `docs/adr/` explains why key structural decisions were made

## ADR status values

Recommended status values:

- **Proposed**: under discussion, not yet adopted
- **Accepted**: approved and current
- **Superseded**: replaced by a later ADR
- **Deprecated**: still informative but no longer the preferred direction

## Naming and numbering

ADRs use a four-digit numeric prefix in creation order.

Examples:

- `0001-adopt-contracts-repo-as-source-of-truth.md`
- `0002-separate-native-game-events-from-standardized-events.md`

The number is stable even if the title changes.

## Template

Use the following structure:

```md
# ADR-000X: Title

- Status: Proposed | Accepted | Superseded | Deprecated
- Date: YYYY-MM-DD

## Context

What problem, pressure, or ambiguity led to this decision?

## Decision

What was decided?

## Consequences

What becomes easier, harder, or more constrained as a result?

## Alternatives considered

What serious alternatives were considered and rejected?

## Related documents

Links to architecture docs, lifecycle docs, schemas, or superseding ADRs.
```

## Guidance

Prefer ADRs that answer questions of the form:

- Why is this the source of truth?
- Why are these two concepts separate?
- Why is this shortcut forbidden?
- Why is this normalization model used?
- Why is this boundary intentionally shaped this way?

Avoid ADRs that merely restate schema contents or endpoint behavior.
