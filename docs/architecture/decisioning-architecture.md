# Decisioning Architecture

## Purpose

This document defines how authorization and policy decisioning fit into the architecture.

## Model

The server-side host acts as the integration layer to a Policy Decision Point (PDP).

At the architectural level:

- the engine acts as the origin of certain enforcement questions
- the host acts as the immediate policy enforcement integration point
- the PDP acts as the authority that returns a decision

This is directly aligned with the Authorization API model, which separates a Policy Enforcement Point (PEP) from a Policy Decision Point (PDP) and defines a transport-agnostic contract between them.

## Why this model fits the project

The engine contains the local facts and interaction timing needed to know when a decision is required.

Examples:

- can this actor open this door?
- can this mutation be applied?
- can this inventory interaction proceed?
- can this object be activated?

The host is better suited than the engine to supply external attributes such as:

- authenticated user identity
- session context
- tenant or environment metadata
- external policy-relevant labels
- historical or administrative attributes not present in engine state

This mirrors the Authorization API expectation that the caller may pass all relevant attributes needed for evaluation in Subject, Resource, Action, and Context structures. 

## Architectural roles

### Engine

The engine is the originator of enforcement points, but not the final authority on externally informed policy questions.

### Host

The host is the system that:

- receives engine decision requests
- maps engine-native facts into authorization model objects
- calls the PDP
- interprets and returns the decision to the engine

### PDP

The PDP is external to this repository and external to the engine. Its policy language and storage are out of scope, which is consistent with the Authorization API model.

## Decision contract shape

The canonical authorization contract should follow the Authorization API information model:

- Subject
- Resource
- Action
- Context
- Decision

The engine-facing contract does not need to use those exact external structures directly, but the host-facing normalized contract should.

## Two-layer model

### Layer 1: engine-native decision request

This is the boundary closest to the engine.

It should capture:
- actor reference
- target reference
- action intent
- local simulation facts
- correlation identifiers

### Layer 2: normalized authorization request

This is the boundary closest to the PDP.

It should capture:
- subject
- resource
- action
- context

The host owns the translation from layer 1 to layer 2.

## Example flow

1. engine encounters an interaction point
2. engine emits a decision request to the host
3. host resolves external identity/session context
4. host maps engine actor/target/action into subject/resource/action/context
5. host calls PDP
6. host returns decision to engine
7. engine proceeds or denies the action

## Metadata and discovery

If the host integrates with an Authorization API-compliant PDP, PDP metadata and endpoint discovery may become relevant. The Authorization API defines metadata including a PDP identifier and access evaluation endpoint.

This repository should therefore define contracts for:
- evaluation request/response
- optional metadata discovery
- optional search endpoints if used later

## Non-goals

This document does not mandate:
- a specific policy engine
- a specific transport binding
- a specific policy language
- whether the server is implemented in Python, TypeScript, or another language

The Authorization API itself is transport-agnostic, with HTTPS as a normative binding and room for other profiles later.