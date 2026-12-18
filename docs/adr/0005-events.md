# ADR 0005 — Record evidence for device changes

**Status** — Proposed

## Context

A controller log misses actions from original remotes, messages exchanged directly between devices and internal changes that have no visible trigger. Older equipment may only expose a front panel.

## Decision

Allow observation to run independently of control. Record external observations and Lindar actions in a common local timeline with source, timing, coverage and uncertainty. Preserve reported facts separately from explanations. Make missing coverage visible. Keep capture and export under user control.

## Alternatives and consequences

Logging only outbound requests is cheap but cannot investigate a system before integration. Capturing every payload creates privacy and storage problems and still misses internal decisions. Selective collectors require explicit coverage metadata and bounded retention.

## Acceptance check

Replay a session with an external input, an observation gap and an unexplained output change while command adapters are disabled. The timeline retains all three, attributes no cause and emits no device commands.
