# ADR 0001 - Simulation-First Development

## Context

Hardware availability slows development and limits automated testing.

## Decision

Develop and validate the gateway in a simulated environment before targeting physical hardware.

## Consequences

* Faster iteration
* Repeatable testing
* Easier CI integration
* Hardware becomes a deployment target rather than a development dependency
