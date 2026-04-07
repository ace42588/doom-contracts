# State Query Lifecycle

## Purpose

This document describes how external consumers retrieve state derived from the engine and host/server.

## Summary

A state query lifecycle begins when an external or internal consumer requests a view of current or recent state and ends when the server returns a projection, snapshot-derived view, or explicit failure.

## Participants

- client or other API consumer
- host/server
- engine instance
- optional state cache or projection layer

## Primary phases

### 1. Query issued

A consumer issues a query.

Examples:

- list players for an instance
- retrieve monster positions
- retrieve door state
- fetch world summary
- fetch a debug projection

### 2. Authorization and request validation

The host/server validates the query, authorizes the caller, and determines the allowed projection.

Different callers may receive different levels of detail.

### 3. Data sourcing

The host/server obtains the data needed to answer the query.

Potential sources include:

- current engine snapshot
- derived host-managed projection
- recent event-derived state cache
- historical retention store

The contract model should not force a single implementation strategy.

### 4. Projection shaping

The host/server transforms source data into the appropriate query response contract.

This is where the distinction between engine-native snapshots and external state views matters.

### 5. Response delivery

The host/server returns a structured response.

The response may include:

- the requested entities or projection
- paging metadata
- consistency metadata
- snapshot timestamp or version
- warnings about partial results where supported

## Freshness and consistency

State query contracts should allow the server to communicate useful consistency information, such as:

- snapshot timestamp
- instance tick or sequence
- derived projection version
- partial or stale indicator

This avoids forcing callers to assume strict real-time consistency when that may not be guaranteed.

## Failure paths

Important failure cases include:

- instance does not exist
- instance exists but is not initialized
- caller not authorized for requested projection
- source data unavailable
- projection generation failed

## Contract touchpoints

This lifecycle primarily exercises:

- `state/entities/*`
- `state/queries/*`
- `state/projections/*`
- `engine/snapshots/*`
- `api/rest/state/*`

## Important invariants

- query responses are not raw engine structs
- a query may be answered from snapshots or derived state
- authorization may affect both visibility and shape
- response contracts should carry enough metadata to describe freshness and scope