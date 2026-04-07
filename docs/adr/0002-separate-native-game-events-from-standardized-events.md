# ADR-0002: Separate native game events from standardized external events

- Status: Accepted
- Date: 2026-04-06

## Context

The platform needs to emit events for multiple purposes:

- internal observability
- lifecycle tracking
- state-change notification
- external interoperability
- standards-aligned security/event signaling

Some of these events are native to the game/platform domain, while others must conform to externally recognized structures such as CAEP or RISC.

If all events are forced into a single model, two problems arise:

1. internal domain truth becomes distorted to fit external standards
2. standardized external payloads become polluted with platform-specific semantics that do not belong there

## Decision

The repository will model native game/platform events separately from externally standardized event families.

Specifically:

- native platform events will live under `events/game/`
- CAEP-aligned events will live under `events/caep/`
- RISC-aligned events will live under `events/risc/`
- mapping rules between them will live under `events/mapping/`

Native game/platform events are the internal source of truth.
Standardized events are projections for interoperability.

## Consequences

### Positive

- native domain events can evolve according to platform needs
- external event families remain semantically clean
- mapping can be one-to-none, one-to-one, or one-to-many without distorting either side
- standards alignment becomes more deliberate and testable

### Negative

- some concepts will exist in both native and standardized forms
- mapping logic must be maintained explicitly
- contributors must resist the urge to treat external standards as the only event model

## Alternatives considered

### 1. Use CAEP or RISC as the only event model

Rejected because many platform-native events have no direct equivalent in those standards.

### 2. Keep only native events and transform them ad hoc in implementation repositories

Rejected because standardized external event contracts are also shared boundary artifacts and belong in this repository.

### 3. Put all events in a single undifferentiated directory

Rejected because it obscures the semantic distinction between internal truth and interoperable projection.

## Related documents

- `docs/architecture/eventing-architecture.md`
- `events/game/`
- `events/caep/`
- `events/risc/`
- `events/mapping/`