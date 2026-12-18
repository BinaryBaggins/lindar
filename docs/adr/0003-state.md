# ADR 0003 — Track requested and observed state separately

**Status** — Proposed

## Context

An IR sender can report transmission even when a closed cabinet blocks the receiver. External remotes can also change device state.

## Decision

Store user intent, command outcome and observed device state separately. Include the source and timestamp of an observation. Invalidate stale readings after restart. Treat unknown as a valid value.

## Alternatives and consequences

Optimistic updates feel immediate but can mislead a user into sending another command. Some controls will show incomplete status.

## Acceptance check

Simulate a successful send with no device feedback. The UI reports the send and leaves the actual volume unknown.
