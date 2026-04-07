# Native Event to Standardized Event

## Purpose

This document describes how native platform events may be mapped into externally standardized event families.

## Summary

Native platform events are the internal source of truth.
Standardized events are interoperability projections.

A native event may:

- map to no standardized event
- map to one standardized event
- map to multiple standardized events

## Source contracts

Typical source contracts include:

- `events/game/*`
- `engine/events/*`
- lifecycle-related native platform events

## Target contracts

Typical target contracts include:

- `events/caep/*`
- `events/risc/*`
- `events/envelope/*`
- `events/delivery/*`

## Mapping rules

### Native occurrence first

Every standardized event mapping begins with an already-occurred native event.

The existence of a standardized event must not be treated as the platform’s only record that the event occurred.

### Classification before translation

Before mapping, the host/server should classify the native event:

- purely internal
- externally relevant but non-standardized
- CAEP-aligned
- RISC-aligned
- multi-family

### Subject and context enrichment

The host/server may enrich the native event with:

- external subject identity
- session identity
- device identity
- tenant identity
- admin-facing reason
- user-facing reason

### Payload construction

Only after classification and enrichment should the event be projected into a standardized family.

## Non-mappable cases

Many native events are not standardized-event candidates.

Examples:

- monster spawned
- decorative state changed
- internal rendering milestone
- replay buffer checkpoint

These should remain native platform events only.

## Potential mapping patterns

### One-to-none

- native: monster spawned
- standardized: none

### One-to-one

- native: session revoked by admin
- standardized: one CAEP-aligned session revocation event

### One-to-many

- native: critical account or player-state change with external consequences
- standardized: one internal audit event plus one CAEP event and possibly one RISC event if relevant

## Delivery distinction

Delivery status is not part of event occurrence.

A standardized event may fail delivery while the native event remains authoritative and recorded.

## Lossiness

Some native details may not fit standardized event schemas and may be omitted.

Conversely, some standardized events require enriched data not present in the native event and therefore added only at projection time.

## Example

### Native event

- type: `player-attribute-changed`
- source: host/server after mutation application
- payload: player entity id, changed attribute, previous value, new value, instance id

### Possible projection

- internal audit event: full native payload retained
- standardized event: projected payload carrying only externally relevant subject, event type, reason, and timestamp

## Invariants

- native events are the internal source of truth
- standardized events are projections for interoperability
- not all native events should be projected
- delivery semantics must remain separate from occurrence semantics

## Open questions

- which native event families are likely to map to CAEP first
- whether some platform-specific event family outside CAEP/RISC should be first-class later