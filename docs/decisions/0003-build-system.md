# Build System

## Context

Business logic should remain independent of hardware and communication protocols.

## Decision

- Use CMake as the build system.
- Use Docker as the reproducible development/build environment.
- Manage dependencies through the Docker image initially.

## Consequences

- Simple build workflow.
- Dependency versions are controlled through Docker image definitions.
- A C++ package manager can be introduced later if dependency complexity increases.