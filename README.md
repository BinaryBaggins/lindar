# Lindar

Open-source, local-first home entertainment platform for unified device control, audio processing and multiroom playback.

Lindar aims to let people choose how their equipment works together. A phone, a physical remote and an automation can share the same controls. Users decide which devices play sound, which display shows video and when the system may change either choice.

**Project status** — early design. No runnable software yet. The technology stack, reference hardware and open-source license are under discussion.

## Where to start

- [Product goals and scope](docs/product.md) describes the intended experience, the first milestone and the longer-term direction.
- [Architecture decisions](docs/adr/README.md) explains the principles under consideration and their trade-offs.
- [Architecture sketch](docs/architecture.md) compares implementation options and hardware requirements.
- [First experiment](docs/first-experiment.md) uses an existing TV and receiver to test one small part of the design.

## A useful first milestone

Control one existing amplifier from a phone on the local network, preserve the selected audio path and show what the system could verify. The same interaction should be testable with simulated devices before anyone buys hardware.
