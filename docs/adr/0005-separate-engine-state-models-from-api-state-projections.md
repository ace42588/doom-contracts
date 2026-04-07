# ADR-0005: Separate engine-native state models from API-facing state projections

- Status: Accepted
- Date: 2026-04-06

## Context

The system needs to expose state to multiple consumers for different purposes:

- host integration
- debugging
- browser queries
- admin tools
- automation
- event derivation
- future alternate clients

The engine may provide snapshots close to its internal simulation structures, but external consumers need stable, purpose-specific views of state.

If engine-native models are exposed directly as transport or API contracts, the result is tight coupling, low compatibility, and a strong incentive to preserve internal layouts that should remain implementation details.

## Decision

The repository will model engine-native state and external API-facing state separately.

Specifically:

- engine-facing snapshots and state exports belong under `engine/snapshots/` and related engine contract areas
- external state entities, query results, and projections belong under `state/entities/`, `state/queries/`, and `state/projections/`

API-facing contracts must not be treated as raw serialized engine structs.

## Consequences

### Positive

- engine internals can evolve without automatically breaking external consumers
- different external consumers can receive purpose-specific projections
- query responses can include consistency and projection metadata without polluting engine-native structures
- authorization and visibility concerns can be applied at the projection layer

### Negative

- additional translation is required between engine-native snapshots and API-facing projections
- some concepts will exist at both engine and external state layers
- contributors must resist the temptation to expose engine structs directly for convenience

## Alternatives considered

### 1. Expose engine snapshots directly as the public state API

Rejected because it couples external consumers to engine internals and makes future compatibility difficult.

### 2. Maintain only API-facing state models and ignore engine-native snapshot contracts

Rejected because the host/server still needs a stable boundary for obtaining state from the engine.

### 3. Use a single state directory for all state concepts

Rejected because it obscures the crucial difference between engine-native exports and external projections.

## Related documents

- `docs/architecture/state-and-mutations.md`
- `engine/snapshots/`
- `state/entities/`
- `state/queries/`
- `state/projections/`