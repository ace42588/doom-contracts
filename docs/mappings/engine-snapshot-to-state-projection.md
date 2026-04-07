# Engine Snapshot to State Projection

## Purpose

This document describes how engine-native snapshots are transformed into external state projections.

## Summary

Engine-native snapshots are host-facing exports of simulation state.
External state projections are stable, purpose-specific views used by APIs, clients, admin tools, or automation.

The two are related but intentionally not identical.

## Source contracts

Typical source contracts include:

- `engine/snapshots/world-snapshot`
- `engine/snapshots/player-snapshot`
- `engine/snapshots/combat-snapshot`
- engine-native entity references within snapshots

## Target contracts

Typical target contracts include:

- `state/entities/*`
- `state/queries/*`
- `state/projections/*`
- `state/diffs/*`

## Mapping rules

### Snapshot entity -> state entity view

Each engine-native entity exported in a snapshot may map to a corresponding external state view.

Examples:

- player snapshot -> player view
- monster snapshot -> monster view
- door snapshot -> door view
- item snapshot -> item view

### Snapshot aggregate -> projection

A single engine-native snapshot may also map to a higher-level projection.

Examples:

- world snapshot -> public world summary
- world snapshot -> debug state projection
- multiple entity snapshots -> nearby-entities response

### Visibility and policy shaping

The host/server may shape the projection according to:

- caller authorization
- projection purpose
- privacy or safety constraints
- debug/admin scope

This is one reason the external projection must remain distinct from the raw engine snapshot.

## Enrichment rules

The host/server may add projection metadata such as:

- projection timestamp
- snapshot version or tick
- freshness indicators
- paging metadata
- partial-result markers

These are projection concerns, not engine-native snapshot concerns.

## Lossiness and non-mappable cases

Some engine-native fields may be omitted from external projections because they are:

- unstable implementation details
- not meaningful to the caller
- security-sensitive
- only useful for debugging in privileged views

Likewise, some external projections may include derived fields not present in a single raw snapshot.

## Example

### Source

World snapshot includes:

- all players
- all monsters
- all doors
- raw positions and state flags
- current tick

### Targets

- public state projection: subset of entities, normalized labels, visibility-filtered fields
- debug state projection: richer internal detail plus consistency metadata

## Invariants

- external state projections are not raw serialized engine structs
- a single snapshot may support multiple projections
- projection shape may vary by audience and purpose
- freshness and consistency metadata belong at the projection layer

## Open questions

- whether debug and admin projections should be separate contract families
- whether some projections should be assembled from events rather than snapshots