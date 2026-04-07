# ADR-0001: Adopt `doom-contracts` as the source of truth for cross-boundary contracts

- Status: Accepted
- Date: 2026-04-06

## Context

The platform is intentionally split across multiple repositories and runtime boundaries:

- a reusable DOOM engine fork
- a host/server that manages engine instances and external integrations
- a web client
- future alternate hosts and consumers

Without a single source of truth for shared contracts, the system would drift toward copied definitions, divergent naming, and incompatible assumptions across repositories.

The project also expects at least some components to evolve and release independently, which makes informal agreement on shared payloads and models insufficient.

## Decision

`doom-contracts` will be the canonical source of truth for all contracts that cross a repository, process, or runtime boundary.

This includes, at minimum:

- engine/host boundary contracts
- authorization request and response models
- event envelopes and event payloads
- state query and projection models
- mutation contracts
- client/server transport contracts
- shared identifiers and primitives

Other repositories may generate or consume artifacts derived from these contracts, but they should not define separate competing sources of truth for the same boundary types.

## Consequences

### Positive

- shared contracts become versionable and reviewable in one place
- server and client can evolve independently while still consuming a common contract package
- the reusable engine fork can expose stable host-facing artifacts without coupling to a single server implementation
- compatibility and breaking changes become easier to reason about

### Negative

- changes that cross boundaries may require coordination through this repository before implementation repos can proceed
- additional tooling is needed for validation and artifact generation
- contributors must be disciplined about not reintroducing copied models in other repositories

## Alternatives considered

### 1. Define contracts in the server repository

Rejected because the engine and client are distinct consumers, and the engine is intended to be reusable outside a single host implementation.

### 2. Define contracts independently in each repository and keep them aligned manually

Rejected because it creates long-term drift and makes compatibility difficult to reason about.

### 3. Use a monorepo and rely on shared internal types only

Rejected for this repository structure because the system is intentionally split across repositories with separate release cadences.

## Related documents

- `docs/architecture/system-overview.md`
- `docs/architecture/repo-boundaries.md`
- `README.md`