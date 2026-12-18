# ADR 0006 — Expose device capabilities through replaceable adapters

**Status** — Proposed

## Context

A network connection does not establish that a device supports remote input selection or state readback.

## Decision

Advertise capabilities individually. Distinguish relative volume, absolute volume, discrete input selection, input cycling and readback. Implement a fake adapter and one physical adapter against the same contract.

## Alternatives and consequences

A universal interface assuming full control would simplify the UI but hide unsupported operations. Capability checks add test cases.

## Acceptance check

With only relative volume and input cycling available, the UI offers step buttons and omits the absolute slider and direct source selector.
