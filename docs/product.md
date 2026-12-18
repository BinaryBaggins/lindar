# Product goals and scope

## Why Lindar exists

A typical living room has several devices that can choose an input, wake another device or redirect sound. Each can make a reasonable decision in isolation. Together they can undo a choice the listener just made. Replacing every component to regain control is expensive and discards working equipment.

Lindar should give the household one place to express what it wants, even when the equipment comes from different generations. A central controller could eventually live in a dedicated box. The software should also run on hardware the user already owns.

## What a user should be able to do

| Situation | Expected behaviour |
| --- | --- |
| Listen to music | Choose the source, room and sound profile. Leave the display off when playback is independent of the TV. |
| Watch a film | Select a display and audio system independently. Recall a film profile without overwriting music settings. |
| Change controls | Move between a physical remote and a phone without setting up the activity again. Show when a device cannot report its current state. |
| Restart equipment | Retain saved preferences. Check what the devices actually did before applying an enabled startup rule. |
| Investigate an interruption | See a timeline of requests, device reports and actions. Identify gaps in the evidence. |
| Replace a component | Keep the rest of the setup and identify which functions are lost or gained. |
| Lose internet access | Continue to control local equipment and play available local media. Explain which external services are unavailable. |

## Scope by stage

1. **Observe one room.** Record the connections and available evidence sources. Build a local timeline from user annotations and device traffic, including coverage gaps. Compare two runs and export a redacted report. This stage must work before Lindar can control any device.
2. **Control one room.** Register an existing receiver, show supported controls, send manual commands over the LAN and inspect the outcome. Exercise success, lost feedback and restarts in a simulator and on real equipment.
3. **Coordinate an activity.** Save named profiles for music and film. Allow users to opt into individual startup and routing rules. Report conflicts instead of repeatedly overriding another controller.
4. **Improve sound.** Explore a measurement microphone, channel alignment, level matching and room correction. Preserve a bypass and compare before and after at matched loudness. This requires access to the relevant audio channels.
5. **Add rooms.** Group and ungroup players, adjust zones independently and measure synchronization. Test video lip sync separately from music playback.

An optional agent could explain an interruption using the event history. Any action it performs must use the same permissions and controls as a human client. Ordinary playback must remain available without an agent.

## Limits and open questions

- Which devices can report power, input and volume independently of the command channel?
- Can existing integrations provide reliable control before a new adapter is needed?
- Which activities require Lindar to carry media itself? Can the source feed the amplifier directly?
- What should happen when a household member changes inputs using an original remote?

The first release does not require a replacement TV operating system, a custom HDMI switch, proprietary firmware modifications or a new streaming client. These can be evaluated independently. Full control of an external device cannot be promised where its interfaces provide no such capability.
