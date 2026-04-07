# Lifecycle

This directory documents the major runtime lifecycles supported by the contracts in `doom-contracts`.

Where the `docs/architecture/` documents describe **static boundaries and ownership**, the lifecycle documents describe **how information and control move through those boundaries over time**.

## Purpose

These documents explain the major end-to-end flows for:

- engine instance creation and teardown
- policy decision requests
- native and standardized events
- state queries
- mutations
- client session establishment and interaction

## Why lifecycle documents exist

The same contract can participate in multiple runtime flows.
For example:

- an engine entity may appear in a snapshot, a query response, an event payload, and a mutation target
- a player reference may participate in decision requests, event subjects, and client-visible state
- a session may exist at the browser layer, the host/server layer, and the external signaling layer

Without lifecycle documentation, those relationships become implicit and implementations start to drift.

## Relationship to architecture docs

- `docs/architecture/` explains **what the boundaries are**
- `docs/lifecycle/` explains **how those boundaries are exercised**

## Reading order

Suggested order:

1. [engine-instance-lifecycle.md](./engine-instance-lifecycle.md)
2. [client-session-lifecycle.md](./client-session-lifecycle.md)
3. [decision-request-lifecycle.md](./decision-request-lifecycle.md)
4. [event-lifecycle.md](./event-lifecycle.md)
5. [state-query-lifecycle.md](./state-query-lifecycle.md)
6. [mutation-lifecycle.md](./mutation-lifecycle.md)

## Conventions

These documents generally describe flows in terms of:

- **originator**: the component that initiates a step
- **boundary**: the contract family being exercised
- **consumer**: the next component receiving the payload
- **result**: the expected outcome or next transition

They are intended to guide contract design, examples, fixtures, and compatibility rules.