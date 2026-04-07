# Decision Request Lifecycle

## Purpose

This document describes the runtime flow for policy-backed decisions that originate from the engine and are fulfilled by the host/server through a policy decision service.

## Summary

A decision lifecycle begins when the engine reaches an enforcement point and ends when the engine receives an allow/deny result or an equivalent failure disposition.

## Participants

- engine
- host/server
- policy decision point (PDP)
- optional audit/eventing subsystems

## Primary phases

### 1. Enforcement point reached

The engine encounters an action that requires a decision.

Examples:

- actor attempts to open a door
- actor attempts to pick up or use an object
- host-mediated mutation requires approval
- a game action with external policy implications is attempted

The engine should construct an **engine-native decision request**, not an external PDP request.

### 2. Engine-native decision request emitted

The engine emits a request across the engine/host boundary.

This request should contain only facts the engine can legitimately know, such as:

- actor reference
- target reference
- action intent
- local simulation context
- instance id
- correlation id

The engine should not invent external subject identifiers or remote policy context.

### 3. Host enrichment and normalization

The host/server receives the engine-native request and enriches it with external context.

Typical enrichment includes:

- authenticated user identity
- browser or server session identity
- tenant/environment metadata
- resource labels or external attributes
- policy-specific request context

The host/server then maps the request into the normalized authorization model:

- subject
- resource
- action
- context

### 4. PDP evaluation

The host/server submits the normalized request to the PDP.

The PDP returns a decision, typically one of:

- allow
- deny
- indeterminate/error

The contract model should not assume that policy decisions are free of latency or failure.

### 5. Host translation back to engine result

The host/server translates the PDP result into an engine-consumable decision response.

This response may include:

- final decision
- reason code
- explanatory metadata
- obligations or constraints if supported later

### 6. Engine applies outcome

The engine either:

- allows the action to proceed
- denies the action
- applies a configured failure posture if the decision could not be completed

## Failure handling

The lifecycle must define what happens when:

- the host/server cannot enrich the request
- the PDP is unavailable
- the PDP returns an invalid response
- the decision times out
- the engine instance terminates mid-request

Possible failure postures include:

- fail closed
- fail open
- defer and retry
- substitute local default policy

These are implementation decisions, but the contract model must make room for explicit failure disposition.

## Audit and eventing

Decision lifecycles may produce native platform events such as:

- decision requested
- decision allowed
- decision denied
- decision failed
- decision timed out

These events are useful for observability and debugging even if they are not emitted to standardized external event streams.

## Contract touchpoints

This lifecycle primarily exercises:

- `engine/decisions/*`
- `authz/model/*`
- `authz/evaluate/*`
- `events/game/*` for native decision outcome events
- `examples/decisions/*`

## Important invariants

- the engine only emits engine-native facts
- the host owns identity and policy enrichment
- the PDP contract is normalized and transport-independent
- the result returned to the engine is simpler than the full external authz exchange unless richer semantics are intentionally introduced