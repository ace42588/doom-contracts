# Identifiers and Correlation

## Purpose

This document describes the identifier domains used across `doom-contracts` and how correlation values should flow across lifecycles.

## Summary

The platform intentionally uses multiple identifier domains because different concepts have different lifetimes, scopes, and owners.

A correlation model is required so that a single action can be traced across:

- client input
- decision request
- mutation application
- resulting events
- resulting state changes

## Identifier domains

Recommended identifier families include:

- instance ids
- engine entity ids
- event ids
- session ids
- subject ids
- mutation ids or request ids
- correlation ids

Each family should be defined in `common/ids/*` or its owning domain directory.

## Scope rules

### Stable within instance

Some ids may be stable only within a single engine instance.

Examples:

- player entity id
- monster entity id
- door entity id

### Stable across system boundaries

Some ids should remain stable across repositories and external APIs.

Examples:

- engine instance id
- event id
- externally visible session id, if exposed

### Ephemeral

Some ids exist only for tracing or request handling.

Examples:

- transient transport message id
- temporary queue id
- retry token

## Correlation rules

A correlation id should be generated at the earliest meaningful point in a user- or system-initiated flow and preserved across downstream contracts when feasible.

Typical flow:

- client input or admin request begins a flow
- host assigns correlation id
- decision request carries correlation id
- mutation request/result carries correlation id
- emitted native events carry correlation id
- state diffs or projections may surface correlation id in debug/admin contexts

## Mapping rules

### Preserve when possible

Identifiers and correlation ids should be preserved across mappings unless there is a strong reason to translate or redact them.

### Translate by domain, not convenience

If an identifier must be translated, the translation should respect domain boundaries.

Examples:

- engine player id -> game subject ref
- game subject ref + session context -> authz subject

### Do not overload ids

An id from one domain should not be reused as if it were a different domain’s identifier just because it is convenient.

## Lossiness and visibility

Some ids may be hidden from some projections.

Examples:

- internal entity ids omitted from public state views
- correlation ids visible only in debug/admin projections
- internal delivery ids hidden from API consumers

## Example

A single action trace might look like:

- client session `cs:8` sends input
- correlation id `corr:123`
- engine-native decision request includes `corr:123`
- authz evaluation request includes `corr:123`
- engine mutation result includes `corr:123`
- resulting native event includes `corr:123`

## Invariants

- identifier domains remain distinct
- correlation is cross-cutting but does not replace domain ids
- ids should be stable only for the scope they actually guarantee
- visibility of ids may vary by projection and audience

## Open questions

- whether correlation ids should always originate in the host/server even for engine-originated internal events
- which ids should be externally documented as stable versus internal-only