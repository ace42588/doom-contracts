# Architecture

This directory documents the architecture of the `doom-contracts` repository and the system boundaries it supports.

`doom-contracts` is not an implementation repository. It defines the shared contracts that allow the engine, host/server, web client, and future alternate runtimes to interoperate without copying or informally redefining boundary types.

The primary architectural concern of this repository is not "how the system is implemented", but "what each subsystem is allowed to assume and exchange".

## Purpose

The documents in this directory explain:

- the high-level system model
- repository and runtime boundaries
- the engine/host contract boundary
- authorization and decisioning interactions
- eventing and standards alignment
- state query and mutation boundaries
- client/server transport boundaries

## Architectural stance

This project follows a few core principles:

1. The engine must remain honest about what it actually knows.
2. The host/server is responsible for identity, session, transport, and policy-service integration.
3. Shared contracts are first-class artifacts and belong in this repository.
4. Native game-domain events and standardized external events are separate but mappable.
5. The engine acts as a policy enforcement point for some operations, while the decision service acts as a policy decision point.

## Reading order

Suggested order:

1. [system-overview.md](./system-overview.md)
2. [repo-boundaries.md](./repo-boundaries.md)
3. [engine-host-boundary.md](./engine-host-boundary.md)
4. [decisioning-architecture.md](./decisioning-architecture.md)
5. [eventing-architecture.md](./eventing-architecture.md)
6. [state-and-mutations.md](./state-and-mutations.md)
7. [client-server-transport.md](./client-server-transport.md)

## Non-goals

These documents do not define:

- engine implementation internals
- server framework choices
- client UI structure
- database/storage choices
- deployment topology

Those belong in implementation repositories.