# Observation model

The first question for any installation is what can be observed without changing its behaviour. Inventory each physical input, output, control link and active application. Give devices local aliases. For every link record the endpoints, direction, collector, scope, active interval and known blind spots. Include unmonitored links.

## Evidence by interface

| Source | Useful evidence | Blind spot |
| --- | --- | --- |
| Manual marker or front panel | A button press, audible interruption or displayed input | Human reaction time and unseen changes between readings |
| IR receiver | A burst and, where decodable, a remote command | Whether the intended device received it, Bluetooth commands |
| HDMI-CEC | Captured frame, logical sender and destination, opcode and operands | Internal decisions, audio payload and messages outside adapter coverage |
| Optical or coaxial S/PDIF | Signal lock and format at a specific measurement point with suitable hardware | A red light alone cannot confirm valid audio or the selected input |
| Local device API | Reported power, input or volume where exposed | Devices may omit changes or return stale values. Mark polling as active. |
| Bluetooth or proprietary remote | An authorized endpoint event where available, otherwise a manual marker | Pairing and private protocols can leave the transport opaque |

For CEC, verify adapter and driver support for [monitor-all mode](https://docs.kernel.org/userspace-api/media/cec/cec-ioc-g-mode.html). Ordinary monitoring can miss directed messages between other participants. Keep logical addresses scoped to a session. Do not infer a device model from an address alone.

## Timeline contract for the prototype

- Use one local recorder clock and a monotonic offset per session. Preserve source sequence numbers and timestamps when available. Record timing uncertainty. For overlapping uncertainty windows leave ordering unresolved.
- Store the evidence source separately from the apparent actor and target. A person reading a display is the observer. The device is the subject. A command is evidence of a request, not completion.
- Mark unavailable collectors, dropped events and blind intervals. Silence during a gap carries no evidence of inactivity.
- Keep analysis separate. Link a hypothesis to supporting and conflicting event IDs. Only attach a causal reference when the underlying evidence supports it.
- Keep metadata locally with configurable expiry. Exclude media payloads, credentials, network addresses, serial numbers and raw remote captures from shared reports. Preview exports before sharing.

## Replay without equipment

[Example JSON Lines session](examples/session.jsonl) is synthetic. Each line contains a session ID, event ID, elapsed milliseconds, uncertainty in milliseconds, source, kind and details. The first record describes coverage. This is an illustrative interchange format and can change.

A viewer should show an optical output reading, a remote press and a later TV speaker reading. The time of the actual switch is unknown. The gap overlaps the press. A correct report cannot claim that the remote caused the switch or that CEC was silent. Replaying the file must never transmit the stored events.
