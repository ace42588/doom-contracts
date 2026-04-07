# Repository Boundaries

## Purpose

This document defines the intended ownership boundaries between repositories.

The objective is not strict isolation. The objective is explicit integration without ambiguity over who owns which contract.

## Repositories

### `doom-ssf`

Owns:

- the reusable engine
- engine-side hooks
- engine-side state export mechanisms
- engine-side mutation application points
- engine-side observability interfaces
- stable host-facing C API or ABI artifacts

Must not own:

- REST API schemas
- browser transport schemas
- host-level identity/session enrichment
- CAEP/RISC delivery logic
- policy service client behavior

### `doom-server`

Owns:

- engine lifecycle
- engine hosting/embedding
- policy evaluation client behavior
- state query services
- mutation orchestration
- event emission and delivery
- authentication and session integration
- rendering transport to clients

Must not own the source-of-truth definitions for shared contracts.

### `doom-web-client`

Owns:

- presentation
- input capture
- client session UX
- debug/admin tooling
- rendering pipeline on the browser side

Must not own canonical state/entity/event definitions.

### `doom-contracts`

Owns:

- all cross-boundary contract definitions
- examples and fixtures
- schema and OpenAPI sources
- generated language artifacts

## Dependency direction

The intended dependency flow is:

- `doom-ssf` -> consumes engine-facing contract artifacts
- `doom-server` -> consumes engine artifacts and shared contracts
- `doom-web-client` -> consumes shared contracts

`doom-contracts` should not depend on implementation details from any of those repos.

## Why this split is necessary

The engine is expected to be reusable outside this project and future alternate consumers are expected at the hook boundary. That means the engine contract cannot be silently defined inside the server implementation.

Similarly, the server and web client are expected to move at different cadences, so shared API/state/event definitions cannot be allowed to drift independently.

## Boundary test

A definition belongs in `doom-contracts` if answering "who else needs to agree on this shape?" yields more than one component.

Examples that belong here:

- a decision request payload from engine to host
- a decision request payload from host to PDP
- an emitted game event envelope
- a `player-view` response shape
- a WebSocket input message schema
- a CAEP-aligned session event payload

Examples that do not necessarily belong here:

- a server-local ORM model
- a client-local component prop type
- engine-private helper structs with no host visibility

## Architectural consequence

Every repo remains free to have richer internal models, but boundary crossings must use published contract shapes from this repository.