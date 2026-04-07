# Client/Server Transport

## Purpose

This document defines the architectural boundary between the web client and the host/server.

## Principle

The client/server transport boundary is not the same as the engine/host boundary.

The client should not talk to raw engine contracts directly unless the server explicitly exposes them as stable transport contracts.

## Main transport categories

The client/server boundary should be split into at least four categories:

1. session and control
2. input
3. rendering/output
4. state and admin queries

## Session and control

The client will usually need to:
- establish or resume a session
- attach to an engine instance
- negotiate capabilities
- receive session-scoped identifiers or stream metadata

These contracts belong under `api/websocket/` and/or `api/rest/sessions/`, depending on transport choice.

## Input

The original DOOM engine is fundamentally driven by input events that become deterministic control commands. The historical architecture turns input into buffered events and ultimately `ticcmd_t`-style commands consumed by the core.

For this platform, the client should send transport-stable input contracts, not engine-private command structs.

Examples:
- keyboard input
- pointer input
- gamepad input
- batched input frame

The host owns translation from client input contracts into engine-consumable input structures.

## Rendering and output

The engine/host boundary may expose framebuffers or render-oriented outputs. The client/server transport layer should expose a separate rendering contract suitable for browsers.

This follows the precedent that DOOM’s core owned abstracted framebuffer data while the platform-specific video system handled presentation details.

Potential transport contracts include:
- frame metadata
- framebuffer descriptor
- encoded frame chunk
- viewport and scaling information

## State and admin queries

The client may also request structured state independent of the render stream.

Examples:
- player list
- monster list
- item positions
- door state
- debug overlays
- admin mutations

These should be modeled as external API contracts, not as engine snapshot internals.

## Why the separation matters

The client and server are expected to evolve independently. A transport contract tailored to browser needs is more stable than leaking engine-facing shapes into the client.

It also allows:
- alternate clients
- alternate render transports
- future WASM/browser-hosted variants
- admin or test clients that use the same APIs without full rendering support

## Security considerations

If the platform later exposes SSF/CAEP-related receiver or transmitter APIs, OAuth and token-handling rules should remain server concerns rather than browser concerns unless explicitly designed otherwise. The CAEP interoperability profile places specific requirements on OAuth token handling and SSF-related scopes for resource servers and receivers.

## Recommended directory split

- `api/rest/`
- `api/websocket/`
- `api/input/`
- `api/rendering/`
- `api/admin/`

## Rule of thumb

If the browser needs it, define it as a client/server transport contract.

If only the engine host needs it, keep it in the engine/host contract family instead.