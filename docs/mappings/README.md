# Mappings

This directory documents how one contract space is translated into another within `doom-contracts`.

If:

- `docs/architecture/` describes **what the boundaries are**
- `docs/lifecycle/` describes **how information moves over time**

then `docs/mappings/` describes **how one model is transformed into another**.

## Purpose

These documents capture durable translation rules between:

- engine-native models and external models
- native game events and standardized events
- engine-native decision requests and normalized authorization requests
- engine snapshots and API-facing state projections
- client transport input and engine-facing input
- session, instance, subject, and identity references

## Why mapping documents exist

Many important boundaries in this system are intentionally modeled twice:

- once in engine-native terms
- once in normalized or externalized terms

That duplication is deliberate, but it creates an obligation to document:

- what maps directly
- what requires host/server enrichment
- what is intentionally not mappable
- where information is lost, added, or normalized

Without explicit mapping rules, implementations will drift and consumers will begin to infer semantics that are not actually guaranteed.

## Relationship to other docs

- `docs/architecture/` explains why boundaries are separate
- `docs/lifecycle/` explains when contracts are exercised
- `docs/mappings/` explains how values and structures move across those boundaries
- `docs/adr/` explains why major modeling decisions were made

## What belongs here

A mapping document belongs here when:

- two contract families represent related but distinct concepts
- host-side enrichment or normalization is required
- a projection or transformation must be kept stable across implementations
- translation rules are semantically important, not just implementation details

## What does not belong here

The following usually do **not** belong here:

- raw schema definitions
- endpoint reference material without translation semantics
- implementation-specific code samples for a single repository
- long-form architecture rationale already covered elsewhere
- routine examples that do not explain a stable mapping rule

## Recommended structure

Most mapping documents should use some variation of this outline:

```md
# Mapping Title

## Purpose

## Source contracts

## Target contracts

## Mapping rules

## Enrichment rules

## Lossiness and non-mappable cases

## Examples

## Invariants

## Open questions
```

## Reading order

Suggested order:

1. `engine-decision-to-authz-request.md`
2. `native-event-to-standardized-event.md`
3. `engine-snapshot-to-state-projection.md`
4. `engine-entity-to-subject.md`
5. `identifiers-and-correlation.md`
6. `instance-session-and-subject-linking.md`
7. `client-input-to-engine-input.md`
8. `mutation-request-to-engine-mutation.md`