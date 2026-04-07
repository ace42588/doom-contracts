# Engine/Host Boundary

## Purpose

This document defines the architectural boundary between the engine and its host.

This is the most important boundary in the system.

## Core rule

The engine boundary is defined in terms of:

- what the engine can observe
- what the engine can request
- what the engine can emit
- what the engine can accept as controlled mutation

It is not defined in terms of host implementation details.

## Why this boundary matters

The original DOOM architecture repeatedly used narrow interfaces between the core and environment-specific subsystems.

Examples include:

- video functions such as `I_InitGraphics`, `I_UpdateNoBlit`, and `I_FinishUpdate`, where the core owns the framebuffer abstraction and the platform layer owns presentation details
- network functions such as `I_InitNetwork`, `doomcom_t`, and `I_NetCmd`, where the engine interacts with a generic shared structure and command boundary rather than a hardcoded network stack
- input integration where events are turned into `ticcmd_t`-style control inputs consumed by the deterministic core

This project should follow the same pattern.

## Boundary responsibilities

### Engine responsibilities

The engine may:

- expose engine-native entities
- expose engine-native state snapshots
- emit engine-native events
- request decisions at explicit enforcement points
- accept explicit host-approved mutations
- accept input commands
- expose rendered framebuffers or render-oriented outputs

The engine may not:

- invent authenticated user identities
- invent external principal identifiers
- own browser session semantics
- own OAuth client credentials
- own SSF stream state
- make assumptions about remote policy engines

### Host responsibilities

The host may:

- enrich engine facts with external identities and sessions
- transform engine-native resources into authorization resources
- call out to a PDP
- expose REST/WS APIs
- translate native game events into standardized events
- manage event delivery and retries
- enforce authentication and authorization around APIs

## Contract families at this boundary

The engine/host boundary should be split into the following contract families:

- `engine/model`
- `engine/hooks`
- `engine/decisions`
- `engine/mutations`
- `engine/snapshots`
- `engine/events`
- `engine/ffi`

## Recommended boundary style

The boundary should be synchronous where simulation correctness requires it, and asynchronous where external observation does not affect simulation correctness.

### Synchronous boundary uses

Use synchronous request/response patterns for:

- "can actor X perform action Y on target Z?"
- "apply approved mutation M now"
- "advance with input frame N"

### Asynchronous boundary uses

Use asynchronous emission for:

- state change observations
- lifecycle notifications
- telemetry/observability
- exportable domain events

## Stable abstraction over raw engine structs

Raw engine structs may inform the boundary but should not automatically become the public contract.

The public contract should prefer stable wrappers over leaking engine-private memory layouts directly. This is particularly important if the boundary is expected to support non-C consumers over time.

## Guiding principle

The prior contract note for this project captured the correct posture: the engine stays honest about what it actually knows, while the host owns identity/session enrichment, transport, and policy-service integration.