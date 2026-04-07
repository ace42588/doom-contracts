# ADR-0003: Keep the engine/host boundary honest about what the engine knows

- Status: Accepted
- Date: 2026-04-06

## Context

The engine is expected to be reusable and to support alternate consumers over time.

The engine can legitimately know about simulation-native concepts such as:

- actors
- targets
- items
- doors
- sectors
- instance-local state
- render output
- simulation timing

It cannot legitimately own higher-level external concepts such as:

- authenticated user identities
- browser session identities
- tenant or customer identifiers
- OAuth client or token semantics
- SSF stream state
- external policy service details

The project’s prior hook-contract work already established the principle that the engine should stay honest about what it actually knows, while the host layer owns identity/session enrichment, transport, and policy-service integration.

## Decision

The engine/host boundary will expose engine-native facts, requests, events, snapshots, and mutations, but it will not require the engine to manufacture external identity, session, transport, or policy-service concepts.

The host/server is responsible for:

- identity enrichment
- session association
- transport integration
- policy-service interaction
- external protocol mapping

The engine is responsible for:

- simulation-native facts
- explicit hook invocation
- decision request origin
- mutation application points
- snapshot/export points
- render output exposure

## Consequences

### Positive

- the engine remains reusable across hosts and runtimes
- the boundary stays smaller and more stable
- identity and policy integration can evolve without distorting engine contracts
- engine-facing tests become easier to reason about because they depend on simulation facts rather than external infrastructure

### Negative

- the host must perform additional enrichment and mapping work
- some flows become two-stage, with engine-native requests translated into richer external forms
- contributors may need reminders not to leak host concerns into engine contracts

## Alternatives considered

### 1. Let the engine contract directly in terms of external users, sessions, and policy contexts

Rejected because it couples the engine to one class of host implementation and invents knowledge the engine does not intrinsically possess.

### 2. Expose raw engine structs everywhere and let consumers interpret them however they want

Rejected because it is unstable, tightly coupled, and unsuitable for long-term cross-runtime compatibility.

### 3. Push more logic into the engine so the host remains thinner

Rejected because it would move non-simulation concerns into the reusable engine layer.

## Related documents

- `docs/architecture/engine-host-boundary.md`
- `engine/model/`
- `engine/decisions/`
- `engine/mutations/`
- `subjects/`