# Event Lifecycle

## Purpose

This document describes how events originate, are enriched, are optionally transformed, and are delivered.

## Two event lifecycles

There are two related but distinct lifecycles:

1. native platform event lifecycle
2. standardized external event lifecycle

A single native event may never leave the platform, may be exposed only through internal APIs, or may be mapped into one or more externally standardized events.

## Native platform event lifecycle

### 1. Event origin

A native platform event originates from either:

- the engine
- the host/server
- an orchestration or admin subsystem

Examples:

- player created
- monster spawned
- door opened
- ammo changed
- engine instance initialized
- mutation applied
- decision denied

### 2. Envelope assignment

The host/server or engine/host adapter assigns the common event envelope fields needed for downstream processing.

Typical fields:

- event id
- event type
- occurrence time
- instance id
- correlation id
- source component

### 3. Internal publication

The event becomes available to internal consumers.

Examples:

- observability pipeline
- API outbox
- admin/debug views
- replay recorder
- standards mapping pipeline

### 4. Retention or discard

Depending on configuration, the event may be:

- retained in an outbox
- persisted in an event log
- delivered immediately and discarded
- folded into derived state only

## Standardized external event lifecycle

### 1. Native event selected for mapping

A native event is identified as relevant to an external signaling domain.

This does not imply a one-to-one mapping. Some native events may not map at all.

### 2. Subject and context enrichment

The host/server enriches the event with external subject and context information.

Examples:

- authenticated subject identity
- device identity
- tenant identity
- session identity
- administrative reason
- user-facing localized reason

### 3. Standardized payload construction

The event is mapped into a standardized contract family such as:

- CAEP
- RISC
- another future event family

The standardized payload should preserve external semantics even when derived from game-native facts.

### 4. Delivery preparation

The standardized event is placed into the appropriate delivery mechanism.

Examples:

- push transmission
- pollable outbox batch
- signed token envelope
- acknowledged stream

### 5. Delivery and acknowledgement

The event is delivered to a receiver or made retrievable by one.

If acknowledgements are supported, delivery state should transition accordingly.

## Failure paths

Important failure points include:

- event generated but envelope assignment failed
- event mapped but external payload validation failed
- event accepted for delivery but receiver unavailable
- delivery attempted but acknowledgement never received

These failures should not silently erase native platform truth.

## Contract touchpoints

This lifecycle exercises:

- `events/envelope/*`
- `events/game/*`
- `events/caep/*`
- `events/risc/*`
- `events/delivery/*`
- `subjects/*`
- `common/localization/*`

## Important invariants

- native game events remain the internal source of truth
- standardized events are projections for interoperability
- mapping may be one-to-none, one-to-one, or one-to-many
- delivery status is not the same as event occurrence