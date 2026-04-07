# ADR-0004: Use a normalized authorization model of subject, resource, action, context, and decision

- Status: Accepted
- Date: 2026-04-06

## Context

The platform requires an externalized decisioning model for cases such as:

- opening a door
- activating or using an object
- approving a host-mediated mutation
- evaluating access to administrative or debug operations

The engine emits simulation-native enforcement requests, but the host/server must normalize those requests before sending them to a policy decision service.

A common vocabulary is needed so that decision requests and responses remain stable across implementations and transport bindings.

## Decision

The normalized external authorization model in this repository will use the following top-level concepts:

- subject
- resource
- action
- context
- decision

This model will be represented under `authz/model/` and used by evaluation request and response contracts under `authz/evaluate/`.

Engine-native decision requests may remain simpler and more simulation-focused, but the host/server must translate them into this normalized model before external policy evaluation.

## Consequences

### Positive

- the decisioning model becomes explicit and portable across policy backends
- engine-native decision requests can stay small and host-neutral
- authorization contracts align with a familiar and widely reusable shape
- client/server, admin, and automation decision paths can share a common external model

### Negative

- translation from engine-native requests into normalized authz requests is required
- some engine concepts may not map cleanly without careful resource/action design
- contributors may need guidance on how much detail belongs in `context` versus other top-level objects

## Alternatives considered

### 1. Use engine-native request shapes directly as the external authorization model

Rejected because engine-native requests are intentionally narrower and should not become the only normalized representation.

### 2. Create a project-specific authorization model unrelated to established practice

Rejected because it adds unnecessary conceptual overhead and weakens interoperability.

### 3. Hide authorization modeling entirely inside the server implementation

Rejected because the normalized authorization request/response shape is a cross-boundary contract.

## Related documents

- `docs/architecture/decisioning-architecture.md`
- `authz/model/`
- `authz/evaluate/`
- `engine/decisions/`