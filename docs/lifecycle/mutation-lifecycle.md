# Mutation Lifecycle

## Purpose

This document describes how externally requested or host-initiated state changes are validated, optionally authorized, applied, and observed.

## Summary

A mutation lifecycle begins when a caller asks to change simulation state and ends when the mutation is either applied, rejected, or fails.

## Participants

- admin or automation caller
- web client through server APIs
- host/server
- optional PDP
- engine instance
- eventing/observability systems

## Primary phases

### 1. Mutation requested

A caller submits a mutation request.

Examples:

- add ammo
- remove ammo
- spawn entity
- set door state
- apply item grant
- modify a player attribute under controlled conditions

### 2. Validation

The host/server validates:

- request shape
- caller authorization
- target instance existence
- target entity existence
- parameter constraints
- operational safety rules

### 3. Optional policy evaluation

Some mutations may require an explicit authorization decision before being applied.

If so, the host/server initiates the decision lifecycle described separately.

### 4. Engine-facing mutation request

The host/server translates the approved mutation into the engine/host mutation contract.

The engine should receive a bounded, explicit mutation request rather than an arbitrary patch to internal memory.

### 5. Mutation application

The engine applies the mutation or rejects it.

The result should indicate:

- applied
- rejected
- no-op
- failed

Optional metadata may include target ids, reason codes, or resulting state hints.

### 6. Observation and downstream effects

A successful mutation should usually lead to at least one observable result, such as:

- a native platform event
- a state diff
- a new snapshot or projection change
- updated client-visible state

## Synchronous versus asynchronous completion

Mutation contracts should distinguish between:

- request accepted for immediate application
- request accepted for asynchronous processing
- request rejected before engine application
- request applied with final result

Even if the initial implementation is synchronous, preserving this distinction in the contracts will reduce future breakage.

## Failure paths

Important failure cases include:

- request invalid
- caller unauthorized
- target missing
- policy decision denied
- engine rejected mutation
- engine instance terminated during application

## Contract touchpoints

This lifecycle exercises:

- `engine/mutations/*`
- `engine/events/*`
- `state/diffs/*`
- `api/rest/mutations/*`
- `examples/mutations/*`

## Important invariants

- mutations are explicit contracts, not arbitrary state patches
- approval and application are separate phases
- mutation success should be externally observable
- failure modes must be contractible and auditable