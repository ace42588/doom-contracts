# Eventing Architecture

## Purpose

This document defines the eventing model for the platform and the distinction between native game events and standardized security events.

## Architectural split

The platform has two event layers:

1. native game-domain events
2. externally standardized security/eventing payloads

These must be related, but they must not be conflated.

## Native game-domain events

Native game events are facts produced by the engine or host about the simulation and its immediate integrations.

Examples:

- player created
- player attribute changed
- monster spawned
- door opened
- ammo changed
- item picked up
- state mutation applied

These are authoritative within the platform even if no external standard has an exact equivalent.

## Standardized external events

Where external interoperability matters, native events may be mapped into standards-shaped payloads.

Relevant standards references in the uploaded materials include:

- CAEP, which defines a profile of the Shared Signals Framework and a set of event types for continuous access evaluation
- RISC, which defines event types for risk incident sharing and coordination
- the CAEP interoperability profile, which establishes interoperability expectations including delivery methods and OAuth-related requirements

## Why the split is necessary

Not every game event is a CAEP or RISC event.

For example:
- "monster spawned" is meaningful to the platform but is not inherently a CAEP event
- "session established" may map cleanly to a CAEP event if the host establishes a user session relevant to a receiver 
- "player attribute changed" might map to a SCIM-oriented or internal admin event rather than a CAEP event

Therefore the repository should model:

- `events/game/*` for native platform events
- `events/caep/*` for CAEP-aligned events
- `events/risc/*` for RISC-aligned events
- `events/mapping/*` for the rules connecting them

## Event envelope

All event families should share a common envelope layer for:

- event identifier
- issuer/transmitter identity
- correlation identifiers
- occurrence time
- delivery metadata

Where a SET-style envelope is used, the structure should accommodate issuer, audience, issued-at, event-type entries, and optional transaction or event-specific claims as appropriate.

## Subject model

The event system must support both simple and compound subjects.

CAEP examples show that complex subjects may combine multiple dimensions such as device and tenant within a single event subject.

This is useful here because the platform may need to relate:
- game player identity
- authenticated user identity
- browser or access session identity
- device/client identity
- tenant/environment identity

## Optional explanatory claims

Where standardized event families support explanatory fields such as `reason_admin`, `reason_user`, and `event_timestamp`, the repository should model them centrally rather than duplicating them per event. CAEP explicitly defines those optional claims and localization patterns.

## Delivery considerations

The CAEP interoperability profile requires receivers to support both push-based and poll-based SET delivery over HTTP.

The host/server may therefore need delivery contracts for:
- push submission
- poll batch retrieval
- acknowledgements
- retries
- stream management metadata

Those delivery contracts belong in this repository if they are shared across components or external integrations.

## Recommended directory split

- `events/envelope/`
- `events/game/`
- `events/caep/`
- `events/risc/`
- `events/mapping/`
- `events/delivery/`

## Guiding rule

Game-domain truth originates in native platform events.

Standardized events are deliberate projections for interoperability, not the internal source of truth.