# Client Session Lifecycle

## Purpose

This document describes the lifecycle of a client session interacting with the host/server and an engine instance.

## Scope

This lifecycle focuses on browser or client interaction sessions, not on underlying OAuth or SSF receiver relationships.

## Primary phases

### 1. Session initiation

A client begins interaction with the server.

Typical actions:

- connect to a session endpoint
- authenticate or present credentials
- request a new or existing engine instance binding
- negotiate supported transport capabilities

### 2. Session established

The host/server assigns or confirms session-scoped identifiers and provides the client with the information needed to proceed.

This may include:

- client session id
- engine instance id
- stream/channel identifiers
- available capabilities
- authorization scope for admin or debug operations

### 3. Active interaction

The client participates in normal operation.

Typical flows:

- send input
- receive render output
- request state queries
- invoke authorized mutations
- receive lifecycle or control messages

### 4. Temporary interruption

The session may be disrupted without being permanently ended.

Examples:

- network interruption
- browser tab suspension
- transport reconnect
- server-side rebinding to the same engine instance

The contract model should make room for resumable interaction where supported.

### 5. Detached or ended

The session is no longer active.

Possible outcomes:

- detached from engine instance but resumable
- fully terminated
- replaced by a new session
- administratively revoked

## Relationship to engine instances

A client session is not necessarily the same thing as an engine instance.

Possible cardinalities include:

- one client session to one engine instance
- multiple client sessions observing one engine instance
- one client session reattached to multiple engine instances over time

The contracts should not collapse these concepts into a single identifier.

## Relationship to external signaling

If the system later emits standardized events related to session state, those should be modeled as projections from host/session truth rather than as the primary source of browser session semantics.

## Failure paths

Important failure cases include:

- authentication failed
- session established but instance unavailable
- session active but render stream unavailable
- session active but input channel rejected
- session revoked while connected

## Contract touchpoints

This lifecycle exercises:

- `api/rest/sessions/*`
- `api/websocket/*`
- `api/input/*`
- `api/rendering/*`
- `subjects/sessions/*`
- `state/projections/*` for client-visible summaries

## Important invariants

- client session identity is distinct from engine instance identity
- the client interacts with transport contracts, not raw engine contracts
- reconnect and resume semantics should be made explicit rather than implied