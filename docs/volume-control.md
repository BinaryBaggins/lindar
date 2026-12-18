# Later control experiment — change volume without changing inputs

## Reference setup

Samsung The Frame (LS03D) → optical S/PDIF → CYP AU-D2 set to TOS → coaxial S/PDIF → Philips HTS5590 set to COAX IN.

The TV has switched back to its own speakers during use. The receiver has also returned to DISC. Volume control from the Samsung remote worked in some HDMI configurations. These are observations from one setup. No CEC trace identifies the cause. The original Philips remote provides a baseline.

## Parts and preparation

Use the existing TV, converter, receiver and Philips remote. For the bridge trial, borrow or use an ESP32 board with a compatible IR receiver and IR transmitter, or an existing local IR bridge that can learn and replay commands. Check that it can distinguish a single press from a held key. A phone on the same network can act as the first controller.

Start at a comfortable low level. Record the initial settings and cable placement. Keep playback in the foreground on the TV throughout each trial. Use the receiver's front panel to check its input and volume.

## Procedure

1. **Baseline.** Disconnect HDMI between TV and receiver for this trial. Select optical output and COAX IN. Press volume down once on the Philips remote. Record the before and after values and whether playback continued. If the baseline fails, resolve audio routing first.
2. **Learn.** Capture three separate short presses of volume down. Check for alternating codes or repeats. Keep the captures private. If the receiver reacts during capture, record the new starting volume.
3. **Replay.** From the phone, send one press through the bridge. Record the request ID and the observed volume. Repeat for five distinct requests. Resubmit one existing ID to check deduplication.
4. **Restart.** Power-cycle the receiver and note the selected input before intervening. If necessary, restore COAX IN manually and record that as a separate startup issue. Repeat the volume test.
5. **Optional comparison.** Reconnect HDMI on the original port and repeat with the same optical path. Change one setting per run. Record any output switch and its timing. Restore the original configuration when finished.

## Trial record

| Run / request ID | HDMI and CEC settings | TV output before / after | Receiver input before / after | Volume before / after | Playback continuous? | Evidence |
| --- | --- | --- | --- | --- | --- | --- |
| Baseline | | | | | | |
| Bridge | | | | | | |
| Duplicate | | | | | | |
| Restart | | | | | | |

**Pass condition.** Each fresh request produces the same single step as the physical remote, including after restart once the source is selected. A duplicate produces no additional step. No command changes routing or interrupts playback. Record manual recovery separately. Five successes demonstrate feasibility only.

**If the test fails.** A bridge transmission with no volume change points to capture, replay or line of sight. If the volume changes but audio disappears, check both device displays and record the time. A repeated symptom with HDMI disconnected rules out live CEC traffic as a necessary trigger for that run.
