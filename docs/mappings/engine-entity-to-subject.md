# Engine Entity to Subject

## Purpose

This document describes how engine-native entities relate to subject concepts used elsewhere in the contract model.

## Summary

Engine entities and external subjects are related, but they are not identical.

An engine entity is a simulation-native object. A subject is a principal-oriented concept used in identity, authorization, and standardized eventing contexts.

The mapping between them is therefore often:

- partial
- host-enriched
- contextual

## Source contracts

Typical source contracts include:

- `engine/model/player`
- `engine/model/monster`
- `engine/model/item` when item ownership or control matters
- `engine/snapshots/*` where entity references are exported

## Target contracts

Typical target contracts include:

- `subjects/game/*`
- `subjects/identity/*`
- `subjects/sessions/*`
- `subjects/resolution/*`
- `authz/model/subject`
- event-family subject structures where relevant

## Core rule

An engine entity may map to a game-native subject reference, but only the host/server may link that reference to external identity or session concepts.

The engine must not invent those higher-level bindings.

## Mapping rules

### Player entity -> game subject

A player-like engine entity may map directly to a `game player subject`.

This mapping should preserve:

- engine instance id
- player/entity id
- role within the instance if relevant

This is the minimal subject mapping that can be derived without external enrichment.

### Player entity -> external subject link

A player entity may also be linked by the host/server to:

- an authenticated human user
- a service principal
- a session-scoped subject
- a tenant-scoped subject view

This is not a direct engine mapping. It is a subject-resolution step.

### Monster entity

A monster or NPC may map to a game-native non-human subject if needed for authorization or event semantics, but it normally does not map to an external identity subject.

### Non-actor entities

Some entities, such as static items or doors, are generally not subjects at all and should instead map to resources or other domain objects.

## Enrichment rules

The host/server may enrich a game-native subject with:

- authenticated user identity
- tenant context
- device or client identity
- session id
- administrative annotations

This enrichment should be expressed through `subjects/resolution/*` rather than by mutating engine-native entity meaning.

## Lossiness and non-mappable cases

Some engine entities have no meaningful external subject representation.

Examples:

- a temporary simulation object with no actor semantics
- an environmental effect
- a decorative entity

These should remain engine-native only.

## Example

### Minimal mapping

- source: `engine/model/player`
- target: `subjects/game/player-subject`

Carries:
- instance id
- player entity id
- player slot or local role if needed

### Enriched mapping

- source: `subjects/game/player-subject`
- target: `subjects/resolution/complex-subject`

Adds:
- authenticated user id
- session id
- tenant id

## Invariants

- engine entities are not automatically external subjects
- host enrichment is required for identity-bearing subject mappings
- non-subject entities should not be forced into subject semantics
- subject linking must preserve domain boundaries rather than flatten them implicitly

## Open questions

- whether NPCs should have a first-class non-human subject form in the initial model
- whether spectator/observer roles should map to the same subject family as active players