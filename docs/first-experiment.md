# First experiment — why did the sound move?

The question is whether the TV changes its output, the amplifier changes its input, or playback falls silent while both selections appear stable. These outcomes can occur in combination. Diagnose them separately.

## Reference installation

Music plays in a TV app on a Samsung The Frame LS03D. Optical S/PDIF feeds a CYP AU-D2 set to TOS. Coaxial S/PDIF then feeds COAX IN on a Philips HTS5590. A separate HDMI cable can connect the receiver to HDMI 1 on the TV. The intended audio path stays optical and coaxial throughout.

Three symptoms have been reported at different times. The TV selected its internal speakers, the receiver displayed DISC, and the receiver displayed COAX IN during silence. No synchronized trace exists for these events. A [similar report for a 2021 Frame](https://eu.community.samsung.com/t5/tv/2021-the-frame-switches-from-optical-to-tv-speaker-at-random/td-p/4503315) establishes a comparable symptom on another generation. Do not assume a shared cause.

## Run the comparison

1. Sketch each connection, including intermediate converters. Record model, firmware if known, app, output format, CEC settings and initial panel readings. Leave unknown fields empty. Keep the source, track and listening level consistent.
2. Begin with the existing setup before attaching diagnostic hardware. Use a separate device to timestamp button presses, app transitions, interruptions and visible display changes. Mark opening a menu as an intervention because it can pause playback.
3. Compare two otherwise equivalent starts. In A keep HDMI 1 connected. In B disconnect HDMI between the TV and the receiver before starting. Keep the same optical path. For each run start playback, wait one minute, press volume down once on the original receiver remote and observe for another minute. Repeat A after B. Record uneventful runs too.
4. If a suitable CEC monitor is available, repeat the connected run with it attached. Log its coverage and any change in device discovery. Keep Lindar in receive-only mode. If the interface registers itself or transmits probes, label that run as instrumented and active.
5. At a failure, record what is visible before touching anything. Mark the time and source of each recovery action separately. Save the timeline and restore the previous setup.

## Read the result

| Observation | Defensible conclusion |
| --- | --- |
| The same symptom occurs with the HDMI link absent | Live commands on that link are unnecessary for this occurrence. |
| The symptom only appears in connected runs | The HDMI connection is a candidate factor. Disconnecting it also changes discovery and link state. |
| A system audio message precedes a switch | The order warrants investigation. Compare equivalent successful runs for the same message. |
| COAX IN remains selected during silence | The label alone cannot establish whether a valid audio stream reached the receiver. Check source playback and signal lock separately if available. |

## Done when

A second person can reconstruct the setup, inspect each run, identify missing evidence and compare successful and failed playback without guessing which events Lindar caused. If the fault does not recur, report that outcome. Finding a root cause is a separate result.

Next, test [manual volume control](volume-control.md) using the recorded baseline.
