# Instance, Session, and Subject Linking

## Purpose

This document describes how engine instances, client sessions, and subject/identity concepts are related without collapsing them into the same identifier space.

## Summary

The system contains several identifiers and domains that are often related but should remain distinct:

- engine instance id
- client session id
- game player/entity id
- subject id
- authenticated user/principal id
- tenant/environment id

This document defines the linking rules between them.

## Source contracts

Typical source contracts include:

- `engine/model/engine-instance`
- `subjects/game/*`
- `subjects/sessions/*`
- `subjects/identity/*`
- `api/rest/sessions/*`
- `api/websocket/*`

## Target contracts

The target of this mapping is usually not a single contract family, but a linked view expressed through:

- `subjects/resolution/*`
- authz subject/context structures
- event subject structures
- server-side session and projection models

## Core rules

### Instance id != session id

An engine instance is a simulation container.
A client session is an interaction context.

They may be linked, but one must not be substituted for the other.

### Player/entity id != authenticated subject id

A player entity is a simulation-native object.
An authenticated subject id belongs to an external identity domain.

They may be linked by the host/server but are not interchangeable.

### Session id may mediate subject binding

A client session often acts as the bridge between:

- authenticated caller identity
- active engine attachment
- player control or observation role

## Common linking patterns

### Direct control

- authenticated user -> client session -> engine instance -> active player entity

### Observation only

- authenticated user -> client session -> engine instance
- no active player entity binding required

### Automation or service control

- service principal -> automation session or control context -> engine instance
- optional player/entity binding depending on behavior

## Enrichment rules

The host/server may produce linked views that combine:

- subject identifiers
- session identifiers
- engine references
- tenant metadata
- role metadata such as player, observer, admin, automation

These linked views should live in resolution/linking contracts rather than by mutating base identifiers.

## Lossiness and non-mappable cases

Not every session has an engine attachment.
Not every engine instance has a user-bound subject.
Not every player entity has an authenticated user behind it.

The mapping model must preserve those partial states explicitly.

## Example

### Controlled play session

- user principal `u:42`
- client session `cs:8`
- engine instance `i:3`
- player entity `p:17`

Linked relationship:

- `u:42` authenticated into `cs:8`
- `cs:8` attached to `i:3`
- `cs:8` controls `p:17`

### Observer session

- user principal `u:51`
- client session `cs:9`
- engine instance `i:3`
- no controlled player entity

## Invariants

- identifiers remain domain-specific
- links are explicit, not inferred by id reuse
- partial linkage states are valid and expected
- subject/session/instance relationships may differ by role and use case

## Open questions

- whether a single session may control multiple entities in some modes
- whether admin sessions should use a separate subject role family