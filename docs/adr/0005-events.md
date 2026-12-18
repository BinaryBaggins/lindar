# ADR 0005 — Record evidence for device changes

**Status** — Proposed

## Context

An input change immediately after a volume press does not establish which device initiated it.

## Decision

Record requests, transmissions, observed changes and timeouts as separate local events. Include timestamps, device aliases, transport and a correlation ID when known. Redact secrets and cap retention.

## Alternatives and consequences

A current-state snapshot is simpler but loses the ordering needed for diagnosis. The history adds storage and privacy costs.

## Acceptance check

Replay an uncorrelated TV output change. The timeline displays an unknown cause without attributing it to the preceding command.
