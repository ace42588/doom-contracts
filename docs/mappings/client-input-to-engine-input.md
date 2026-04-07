# Client Input to Engine Input

## Purpose

This document describes how client/server transport input is mapped into engine-consumable input.

## Summary

The client sends browser- or device-oriented input contracts.
The host/server translates those contracts into engine-facing input appropriate for the simulation step model.

The browser should not be coupled directly to engine-private input structures.

## Source contracts

Typical source contracts include:

- `api/input/keyboard-input`
- `api/input/pointer-input`
- `api/input/input-batch`
- session-scoped transport messages carrying input

## Target contracts

Typical target contracts include:

- engine-facing input command structures
- tick-aligned control batches
- host-side input queueing abstractions at the engine boundary

## Mapping rules

### Keyboard input

Keyboard events map to action intents or button-state transitions meaningful to the engine.

Examples:

- key down -> action asserted
- key up -> action released
- repeated key input -> sustained action state or repeated command depending on the input model

### Pointer input

Pointer movement maps to turn/aim deltas or other configured analog input semantics.

### Input batching

Client input may be batched over transport and then aligned by the host/server to the engine’s simulation cadence.

This alignment may involve:

- ordering
- deduplication
- timestamp normalization
- tick assignment

## Enrichment rules

The host/server may add:

- session identity
- instance identity
- transport timestamps
- sequencing information
- anti-replay or validation metadata

These are transport concerns and should not appear as if they were engine-native input facts.

## Lossiness and non-mappable cases

Some browser/device input nuance may be intentionally collapsed into simpler engine-facing controls.

Examples:

- high-frequency pointer micro-movements
- platform-specific key semantics not represented in the engine model
- unsupported device gestures

## Example

### Source

Transport input batch:

- session id
- key down `W`
- pointer delta `dx=12`
- timestamp `t1`

### Target

Engine-facing batch:

- forward movement asserted
- turn delta derived from pointer movement
- assigned simulation tick or host-side queue position

## Invariants

- client input contracts are transport-facing, not engine-facing
- the host/server owns cadence alignment and normalization
- unsupported client input must fail or degrade explicitly rather than silently changing semantics

## Open questions

- whether the initial contracts should model high-level intents or device-level events as the primary input abstraction
- whether replay-oriented input needs its own transport family later