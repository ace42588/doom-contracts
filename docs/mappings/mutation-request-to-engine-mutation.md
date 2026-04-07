# Mutation Request to Engine Mutation

## Purpose

This document describes how an external or host-originated mutation request becomes a bounded engine mutation.

## Summary

A mutation requested through an API, admin surface, or automation path must be validated and then translated into an explicit engine-facing mutation contract.

The engine should never receive arbitrary state patches as a public integration mechanism.

## Source contracts

Typical source contracts include:

- `api/rest/mutations/*`
- admin-oriented mutation request contracts
- automation-generated mutation request contracts

## Target contracts

Typical target contracts include:

- `engine/mutations/*`
- `engine/events/*`
- `state/diffs/*` as downstream observable results

## Mapping rules

### Request normalization

The host/server first normalizes the inbound request into a mutation intent with:

- target instance
- target entity or scope
- requested change
- caller identity or origin class
- correlation id

### Validation and authorization

Before translation to an engine mutation, the host/server performs:

- shape validation
- target existence checks
- caller authorization
- optional policy evaluation
- range and safety validation

### Engine mutation construction

Once approved, the host/server constructs an explicit engine mutation request.

Examples:

- add ammo request
- remove ammo request
- spawn entity request
- set door state request

## Non-mappable cases

The following should not map into public engine mutations:

- arbitrary memory patch requests
- unbounded JSON patch against engine state
- requests that rely on engine-private field knowledge with no stable contract

## Lossiness

Some external mutation request fields may be host-only and not forwarded to the engine.

Examples:

- administrative justification text
- caller authentication metadata
- transport-level request ids beyond the chosen correlation model

## Example

### Source

Admin mutation request:

- instance id
- player id
- operation `add-ammo`
- amount `20`
- reason `debug-grant`

### Target

Engine mutation:

- instance id
- target player reference
- mutation type `add-ammo`
- amount `20`
- correlation id

## Invariants

- public mutation requests are not arbitrary engine patches
- validation and approval precede engine application
- the engine receives explicit, bounded mutation semantics
- resulting state change should be externally observable

## Open questions

- whether some host-only mutation categories should never map to engine mutations directly
- whether asynchronous mutation acceptance needs a first-class mapping mode initially