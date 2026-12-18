# ADR 0004 — Make automatic corrections opt-in

**Status** — Proposed

## Context

A controller that repeatedly restores a saved activity could override a deliberate choice made using a second remote.

## Decision

Observe discrepancies by default. Enable corrections per rule and device. Manual changes through Lindar suspend conflicting corrections until explicitly resumed. Bound correction attempts and report unresolved conflicts. Never automatically retry relative or toggle commands.

## Alternatives and consequences

Continuous reconciliation would recover more failures unattended but risks loops and unexpected volume changes. Users may need to resolve conflicts.

## Acceptance check

Simulate a device repeatedly changing its input. With no rule enabled the controller issues zero commands. An enabled rule stops at its configured limit.
