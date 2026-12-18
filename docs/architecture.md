# Architecture sketch

## Who decides what happens?

A user chooses the desired setup. A local controller decides which commands to issue. Each device still owns its actual state and may change it without warning. The controller must account for a second remote, a power cycle and devices that never acknowledge a command.

## Observation comes first

The first build needs a session recorder, a trace importer and a timeline viewer. Run them locally against a [synthetic session](examples/session.jsonl). Add a monitor for real traffic after the viewer can represent uncertainty and missed events. See the [observation model](observations.md). No command adapter is required to collect or inspect evidence.

## Later control prototype

| Component | Responsibility | Candidate for the control prototype |
| --- | --- | --- |
| Client | Submit one action and show its outcome | Mobile web page in SvelteKit |
| Controller | Validate capabilities, serialize actions per target and assign a request ID | One ASP.NET Core process with a small HTTP API |
| Device adapter | Translate actions and report available evidence | In-memory fake first, then an ESPHome IR bridge |
| Event history | Correlate user actions, sends and observations | Local SQLite database with bounded retention |

These are candidates. Start with a single process and a fake adapter. A developer machine is enough. A dedicated Linux host becomes useful when the system needs to stay available with the PC off. Evaluate an existing Home Assistant installation as a host for the control prototype before building a separate service.

## One command, end to end

1. A paired client requests one volume-down step on the receiver with a unique request ID.
2. The controller checks support and records the request. A repeated request with the same ID returns the previous outcome.
3. The adapter sends one button press. Its report distinguishes a rejected command, an attempted transmission and a confirmed result.
4. If the device offers no readback, the UI shows “Sent · volume unknown”. A human can record a separate observation. A timeout never triggers another volume step.
5. A TV output change generates its own observation. Record its cause as unknown unless evidence links it to a command.

Keep the API on loopback for simulation. Require authentication before exposing control on the LAN. Give optional agents scoped access through the same actions as the UI. Start with history lookup only. Keep tokens, raw captures and device identifiers out of published traces.

## What needs a different signal path?

| Goal | Prerequisite | Candidate to evaluate |
| --- | --- | --- |
| Music with the TV off | Independent player feeding an amplifier input | Network audio client with a compatible output |
| Multiroom music | A player per zone and repeatable timing measurements | Music Assistant and Sendspin |
| Per-speaker correction | Measurement microphone, decoded channels and an output path for each processed channel | CamillaDSP and a measurement workflow |
| TV as display only | External media source and separate audio routing | Direct video connection to the TV, with playback compatibility checked per source |

A controller beside the optical cable cannot apply filters to individual channels inside the receiver. A stereo signal duplicated by the receiver also gives the upstream processor no independent access to the rear speakers. Verify the audio path before buying a multichannel interface.

## Research boundaries

Keep HDMI switching, protected video playback and custom boards outside the first build. Investigate firmware separately only after identifying the hardware revision, storage layout and a recovery path that works with a failed boot. Never require users to flash a device for basic control.
