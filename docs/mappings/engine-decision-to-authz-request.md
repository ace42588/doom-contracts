# Engine Decision to Authorization Request

## Purpose

This document describes how an engine-native decision request becomes a normalized authorization request.

## Summary

The engine reaches an enforcement point and emits a simulation-native decision request.
The host/server then enriches and normalizes that request into an authorization request expressed in terms of:

- subject
- resource
- action
- context

## Source contracts

Typical source contracts include:

- `engine/decisions/*`
- `engine/model/*`
- `engine/snapshots/*`

## Target contracts

Typical target contracts include:

- `authz/model/subject`
- `authz/model/resource`
- `authz/model/action`
- `authz/model/context`
- `authz/evaluate/evaluate.request`

## Two-layer model

### Layer 1: engine-native decision request

The engine emits only facts it can legitimately know.

Examples:

- actor reference
- target reference
- intended action
- local simulation context
- instance id
- correlation id

### Layer 2: normalized authorization request

The host/server maps the engine-native request into an authorization model suitable for PDP evaluation.

This model adds structure and may add external attributes.

## Mapping rules

### Actor -> subject

The engine actor reference maps first to a game-native subject reference.

The host/server may then enrich it into a fuller authz `subject` by adding:

- authenticated principal id
- tenant metadata
- client/session metadata
- administrative or environmental attributes

### Target -> resource

The engine target reference maps to an authorization `resource`.

Examples:

- door entity -> door resource
- item entity -> item resource
- engine instance -> instance resource
- admin control surface -> control resource

### Intended action -> action

The engine action intent maps to an authz `action`.

Examples:

- `open-door` -> `open`
- `pickup-item` -> `pickup`
- `modify-ammo` -> `modify`
- `attach-session` -> `attach`

The mapping should prefer a stable action catalog over ad hoc strings.

### Local context -> context

Simulation-local context maps into authz `context`.

Examples:

- current map/level identifier
- entity relationship facts
- distance or proximity hints if allowed
- current phase or mode
- request origin such as gameplay, admin, or automation

## Enrichment rules

The host/server may add context that the engine does not know directly, such as:

- authenticated user identity
- device identity
- network/session context
- tenant labels
- policy-specific request annotations

The engine must not attempt to synthesize these values.

## Lossiness and non-mappable cases

Some engine-native detail may be dropped from the normalized authz request if it is not policy-relevant or not representable in the stable external model.

That lossiness should be deliberate.

Conversely, some authz context has no engine-native equivalent and therefore appears only after enrichment.

## Example

### Source

Engine-native request:

- actor: player entity `p:17`
- target: door entity `d:9`
- action: `open-door`
- instance: `i:3`
- correlation id: `c:abc123`

### Target

Normalized authz request:

- subject: player-subject linked to authenticated user/session
- resource: door resource for `d:9`
- action: `open`
- context:
  - instance `i:3`
  - origin `gameplay`
  - correlation `c:abc123`

## Invariants

- engine-native requests remain simulation-focused
- the host owns normalization and enrichment
- normalized authz requests should not depend on raw engine memory layout
- correlation must survive the translation

## Open questions

- whether action names should be engine-specific, generic, or dual-mode
- whether resource types should be flattened or namespaced by domain