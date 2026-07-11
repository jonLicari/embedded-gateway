# ADR 0002 - Layered Architecture

## Context

Business logic should remain independent of hardware and communication protocols.

## Decision

Separate the system into application, device, transport, and hardware abstraction layers.

## Consequences

* Improved portability
* Easier testing
* Reduced coupling
* Simpler maintenance
