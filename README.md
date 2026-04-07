# doom-contracts

`doom-contracts` is the source of truth for cross-component contracts in the DOOM integration platform.

It defines the shared models, schemas, protocol shapes, examples, and generated artifacts used by:

- the reusable DOOM engine fork
- the host/server responsible for engine lifecycle, policy evaluation, state access, and event emission
- the web client
- future alternate hosts such as WASM or other non-Python/non-JavaScript runtimes

The goal is to keep the system **loosely coupled and highly integrated** by making boundaries explicit, versioned, and reusable.

## Scope

This repository owns the contracts that cross a repository or runtime boundary, including:

- engine hook and host integration contracts
- authorization/decision request and response models
- state query and mutation contracts
- event envelopes and event payloads
- transport-facing API contracts
- canonical examples and validation fixtures
- generated language-specific artifacts

This repository does **not** own implementation logic for the engine, server, or client.

## Design principles

### 1. Contracts are first-class artifacts

If a structure crosses a boundary, it belongs here.

That includes:

- a C engine callback payload
- a REST response body
- a WebSocket message
- a decision request to a PDP
- a CAEP/RISC-style event payload
- a shared entity identifier or correlation identifier

### 2. The engine stays honest about what it knows

The engine contract surface is intentionally limited to concepts the engine can actually observe or act on directly. Identity enrichment, session mapping, transport concerns, and external policy-service integration belong to the host layer, not the engine itself.

### 3. Standardized and native events are distinct

This repository supports both:

- native game-domain events
- externally standardized security/eventing formats

CAEP defines a profile of the Shared Signals Framework for continuous access evaluation events, while RISC defines a set of event types for risk incident sharing. Those event families should be modeled deliberately rather than mixed with arbitrary internal game events.

### 4. Authorization is a boundary, not an implementation detail

The authorization contract model follows the subject/resource/action/context/decision shape used by the Authorization API, which is designed for communication between policy enforcement points and policy decision points. 

### 5. Shared definitions are imported, not copied

Schemas, examples, and generated artifacts should be consumed from this repository or from packages produced by it. No repo should maintain its own divergent copies of shared contract definitions.

## Repository layout

```text
doom-contracts/
├── common/
├── engine/
├── authz/
├── events/
├── state/
├── api/
├── subjects/
├── examples/
├── fixtures/
├── schemas/
├── generated/
└── docs/
```

### common/

Reusable primitives and shared building blocks used across the rest of the repository.

Examples:
- identifiers
- timestamps
- coordinates
- metadata
- error shapes

### engine/

Contracts at the engine/host boundary; what the engine knows and emits.

Examples:
- engine-facing entity models
- hook payloads
- decision request/response shapes
- mutation request/result shapes
- snapshots
- engine-originated events
- FFI-facing contract artifacts

### authz/

Authorization-facing information model and request/response contracts.

Examples:
- subject
- resource
- action
- context
- decision
- evaluation request/response
- engine-to-authz mapping definitions

### events/

Event envelopes, event taxonomies, and mappings.

### state/

Externalized state models and query-oriented projections; what external consumers query and view.

### api/

Transport-facing API contracts.

### subjects/

Subject and identity composition across domains.

### examples/

Human-readable and machine-validated examples for each contract family.

### fixtures/

Validation and compatibility fixtures, including:
- valid samples
- invalid samples
- golden fixtures
- scenario bundles

### schemas/

Primary schema sources and transport specifications.

### generated/

Generated artifacts for consumers in supported languages.

### docs/

Supporting documentation, including:
- architecture notes
- lifecycle documentation
- mapping rules
- ADRs
- compatibility guidance

## Dependency model

This repository should sit at the center of the dependency graph.

Expected flow:
- `doom-ssf` consumes engine-facing contract artifacts
- `doom-server` consumes contract packages/specifications
- `doom-web-client` consumes contract packages/specifications
`doom-contracts` should not depend on implementation details from those repos.

## What belongs here

Add something to doom-contracts when any of the following is true:
- more than one component must agree on its shape
- it crosses a process or runtime boundary
- it is part of a public or semi-public integration contract
- it needs compatibility guarantees
- it should be validated independently of implementation code

## What does not belong here

Do not put these here unless they are part of an explicit contract artifact:
- server business logic
- engine implementation code
- rendering logic
- one-off debug payloads with no boundary significance
- repo-local utility types that never cross a boundary

## Standards alignment

This repository is designed to support integration patterns influenced by:
- the Shared Signals Framework / CAEP model for transmitter/receiver eventing and continuous access evaluation events
- the RISC event taxonomy for risk/security event signaling
- the Authorization API model for PDP/PEP authorization exchange using subject, resource, action, context, and decision structures

Not every internal game event or engine interaction should be forced into those standards directly. Native game contracts and standardized external contracts are intentionally modeled separately.

## Typical workflow

1. Define or update the contract in the appropriate directory.
2. Add or update examples in `examples/`.
3. Add validation cases in `fixtures/`.
4. Regenerate language-specific artifacts in `generated/`.
5. Update compatibility/versioning notes if required.
6. Release a new package/version.
7. Update consuming repositories to the new version.

## Initial priorities

The first contract families to stabilize should be:

1. `common/`
2. `engine/decisions/`
3. `authz/model/`
4. `engine/mutations/`
5. `engine/events/`
6. `events/envelope/`
7. `state/entities/`
8. `api/rest/`

These define the minimum viable shared boundary between the engine, host/server, and client.

## Contributing

When adding or changing a contract:
- preserve clear ownership boundaries
- prefer additive evolution over mutation of existing semantics
- avoid coupling engine-native concepts directly to host/session/identity concepts
- provide at least one valid example and one invalid fixture
- document breaking changes explicitly

## Status

This repository is intended to become the canonical contract package for the DOOM integration platform. Early structure favors long-term maintainability over short-term convenience.