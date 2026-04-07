# State and Mutations

## Purpose

This document defines the architecture for exported state and externally requested mutations.

## Distinction

State and mutations are related, but they are not the same thing.

- state contracts describe what external consumers may observe
- mutation contracts describe which controlled changes external consumers may request or which changes the host may apply to the engine

## State architecture

The platform should expose multiple views of state rather than assuming that engine-internal state is itself the API.

Recommended state layers:

1. engine-native snapshots
2. normalized external entity views
3. query/projection-specific responses

### Engine-native snapshots

These are closest to the engine and intended for host integration, testing, or replay use.

### External entity views

These are stable, normalized representations for external consumers.

Examples:
- player view
- monster view
- item view
- door view

### Query/projection responses

These are tailored for API use cases.

Examples:
- list all players in an instance
- get world state summary
- list nearby entities
- list doors and current state

## Why not expose raw engine memory layouts

The engine’s internal structs are implementation details with low stability and high coupling risk.

The public state model should be based on stable contracts rather than whatever fields happen to be convenient in a given engine revision.

## Mutations architecture

Mutations are explicit, bounded requests to change simulation state.

Examples:
- add ammo
- remove ammo
- set door state
- spawn entity
- despawn entity
- change inventory
- apply scripted effect

Each mutation should have:
- a request contract
- validation semantics
- a result contract
- correlation identifiers
- clear failure modes

## Mutation authority

Mutations may originate from:
- admin tools
- automated policy actions
- test harnesses
- game-control integrations

But the engine should only accept them through explicit host-mediated mutation contracts.

## Why this matters

Unbounded mutation surfaces cause versioning problems and security problems.

A small set of explicit mutation contracts:
- makes compatibility manageable
- keeps audit trails meaningful
- makes policy decisions enforceable
- allows replay and test fixtures to remain stable

## Relationship to decisioning

Some mutations may require prior decisioning.

For example:
- a direct admin mutation may be allowed through an admin path
- an in-simulation action may require a PDP-backed decision before the corresponding mutation is applied

That separation should remain explicit:
- decision contracts answer whether something is allowed
- mutation contracts perform the approved change

## Relationship to events

Successful mutations should generally produce native game-domain events or state diffs that can be observed externally.

This supports:
- observability
- auditability
- synchronization with external systems
- downstream standardized event mapping where relevant

## Recommended directory split

- `state/entities/`
- `state/relationships/`
- `state/queries/`
- `state/projections/`
- `state/diffs/`

and separately:

- `engine/mutations/`

The split exists because mutation authority belongs at the engine/host boundary, while state query shapes belong at the external observation boundary.