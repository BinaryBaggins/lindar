# ADR 0001 — Keep core control local

**Status** — Proposed

## Context

A user should be able to adjust the receiver when the internet is down. Streaming providers may still require a connection.

## Decision

Run device commands and store settings on the local network. Keep cloud integrations optional. Route web, remote and agent actions through one controller.

## Alternatives and consequences

A cloud service would simplify remote access but would add an external dependency to basic controls. Local hosting requires pairing and maintenance.

## Acceptance check

Disconnect WAN access while playing a local source. A paired phone can still lower the volume.
