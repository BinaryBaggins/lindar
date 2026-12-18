# ADR 0002 — Separate media routing from device control

**Status** — Proposed

## Context

A media path describes where audio and video travel. A control path describes how a device receives commands. Some protocols couple these functions, while other installations combine several transports. A fixed association between the two would restrict the equipment that can be reused.

## Decision

Represent sources, sinks and selected media routes independently of command transports. Bind each operation to a device capability. Require an explicit routing action or an enabled rule to change the intended route. Report unavoidable side effects of an adapter where known.

## Alternatives and consequences

A single connection model is simpler for tightly integrated systems. Separate models require more configuration and validation but allow a controller to change without rewiring the media path. External devices can still change routes autonomously.

## Acceptance check

Replace a simulated network control adapter with an infrared adapter. The saved audio and video routes remain valid. Capabilities lost in the substitution become unavailable to clients.
