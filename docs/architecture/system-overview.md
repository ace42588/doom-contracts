# System Overview

## Summary

The platform consists of four major elements:

1. a reusable DOOM engine fork
2. a host/server that manages engine instances and external integrations
3. a web client that renders engine output and sends input
4. a contracts repository that defines the shapes exchanged across those boundaries

This repository documents and defines the fourth element.

## High-level model

At runtime, the system behaves roughly as follows:

- the web client sends user input to the host/server
- the host/server forwards input to a running engine instance
- the engine advances game state
- the engine emits observations, requests decisions, and accepts approved mutations through the host boundary
- the host/server exposes state through APIs and emits externalized events
- the web client receives rendered output and state as needed

## Architectural roles

### Engine

The engine is responsible for:

- deterministic game simulation
- engine-native state
- engine-native entities and interactions
- render output generation
- hook invocation at defined integration points

The historical DOOM codebase already demonstrates a pattern of abstracting platform-specific systems behind interfaces such as video, audio, input, and networking. For example, DOOM's video system exposes engine-facing functions like `I_InitGraphics`, `I_UpdateNoBlit`, `I_FinishUpdate`, and `I_WaitVBL`, while the core owns the framebuffer abstraction. 

That pattern is the correct precedent for this project: preserve a narrow engine-facing abstraction and keep host-specific concerns outside the core simulation.

### Host/Server

The host/server is responsible for:

- instance lifecycle
- user/session association
- transport protocols
- policy decision integration
- event delivery
- external state query/mutation APIs
- mapping engine-native data into external contracts

### Web Client

The web client is responsible for:

- rendering server-provided engine output
- capturing user input
- maintaining user-facing session state
- invoking state/query/mutation endpoints as permitted

### Contracts Repository

`doom-contracts` is responsible for:

- shared entity identifiers and primitives
- engine/host contract definitions
- authorization request/response models
- event envelopes and event payloads
- state query and mutation models
- API and transport schemas
- examples, fixtures, and generated artifacts

## Contract-first boundary model

The architecture is contract-first. A structure belongs in `doom-contracts` when any of the following are true:

- more than one repo must agree on it
- it crosses a process boundary
- it crosses a runtime boundary
- it requires compatibility guarantees
- it should be validated independently of implementation code

## Why the contracts repo exists

This platform intentionally separates:

- reusable engine code
- independently deployable host/server code
- independently deployable client code

That separation only works if shared contracts are explicit and versioned. Otherwise the system devolves into copied types and undocumented assumptions.

## Key architectural constraint

The engine must not pretend to know concepts that are really owned by the host/server, such as:

- authenticated user identity
- browser session identity
- OAuth or SSF receiver identity
- external tenant identity
- policy service details
