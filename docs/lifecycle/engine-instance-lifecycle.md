# Engine Instance Lifecycle

## Purpose

This document describes the lifecycle of a hosted DOOM engine instance from creation through teardown.

## Scope

This lifecycle covers:

- instance creation
- initialization
- active execution
- suspension or idle states
- shutdown
- teardown and final event emission

It does not prescribe deployment or infrastructure details.

## Lifecycle phases

### 1. Requested

An external actor or internal control plane requests creation of a new engine instance.

Typical triggers:

- a user starts a new session
- an admin requests a managed instance
- a test harness provisions an instance
- an automation creates a temporary simulation

At this phase, the host/server is responsible for assigning an instance identifier and selecting the initial runtime configuration.

### 2. Provisioned

The host/server has allocated the resources necessary to start the instance.

This may include:

- selecting or allocating a process or worker
- loading WAD/configuration resources
- preparing host adapters
- preparing event sinks
- preparing decision providers
- preparing mutation bridges

At this phase, the instance exists as a host-managed resource, but the engine may not yet be ready to accept input.

### 3. Initialized

The engine has completed startup and is able to:

- accept input
- emit snapshots and events
- request decisions
- accept approved mutations
- provide render output

Initialization should result in at least one observable state transition or lifecycle event so external consumers can distinguish "allocated" from "ready".

### 4. Active

The engine instance is advancing simulation and participating in the runtime flows described elsewhere in this directory.

While active, the instance may:

- receive client input
- emit native game events
- issue decision requests
- produce render output
- answer state queries via the host/server
- accept host-mediated mutations

### 5. Quiescent or Detached

An instance may remain alive while no client is actively attached.

Typical reasons:

- a user temporarily disconnects
- an admin keeps the instance available for inspection
- a replay or recording remains mounted
- the system supports resumable sessions

In this phase, the instance may continue simulation, pause simulation, or remain read-only depending on server policy. The contracts should not assume one implementation choice.

### 6. Terminating

The host/server has begun orderly shutdown.

Typical actions:

- stop accepting new input
- finish or cancel in-flight decision requests
- flush pending events
- emit final lifecycle events
- capture terminal snapshots if configured

### 7. Destroyed

The engine instance no longer exists as a runnable object.

At this point:

- instance-specific input is invalid
- mutation requests must be rejected
- query behavior must be explicitly defined by the server, such as 404, tombstone metadata, or historical lookup behavior

## Contract touchpoints

This lifecycle exercises several contract families:

- `engine/model/engine-instance`
- `engine/hooks/lifecycle-hook`
- `engine/snapshots/*`
- `engine/events/*`
- `state/projections/*`
- `api/rest/instances/*`
- `api/websocket/*`

## Recommended lifecycle events

Native platform events should distinguish at least:

- instance requested
- instance provisioned
- instance initialized
- instance attached
- instance detached
- instance terminating
- instance destroyed

These should remain native platform events even if some are later mapped into broader external observability or security signals.

## Failure paths

Important failure transitions include:

- requested -> failed to provision
- provisioned -> failed to initialize
- active -> crashed
- terminating -> forced destroy

The contract model should allow failures to carry:

- instance id
- correlation id
- failure category
- human-readable explanation or reason
- machine-readable error code

## Open questions for later

- whether paused and detached are distinct states
- whether terminated instances are queryable historically
- whether initialization always emits a full snapshot
- whether instance creation is synchronous or eventually consistent from the API perspective