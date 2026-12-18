# Lindar

Open-source, local-first home entertainment platform for unified device control, audio processing and multiroom playback.

Lindar aims to let people choose how their equipment works together. A phone, a physical remote and an automation can share the same controls. Users decide which devices play sound, which display shows video and when the system may change either choice.

**Project status** — early design. No runnable software yet. The technology stack, reference hardware and open-source license are under discussion.

## Why Lindar?

In J. R. R. Tolkien’s Quenya, [*Linda*](https://www.eldamo.org/content/words/word-828529721.html) means “singer”. Its plural, *Lindar*, means “the Singers” and is the name the Teleri used for themselves.

The plural is what drew us to the name. A choir brings distinct voices together. Lindar aims to do the same for equipment from different makers and generations, so you can keep the speakers you love when you change the rest of your system.

## Where to start

- [Product goals and scope](docs/product.md) describes the intended experience, the first milestone and the longer-term direction.
- [Architecture decisions](docs/adr/README.md) explains the principles under consideration and their trade-offs.
- [Architecture sketch](docs/architecture.md) compares implementation options and hardware requirements.
- [First experiment](docs/first-experiment.md) investigates unexpected changes to audio routing.
- [Observation model](docs/observations.md) describes what different generations of equipment can reveal.

## First milestone — explain what changed

Record a listening session without sending device commands. Put remote inputs, messages between devices and visible state changes on one timeline. Show what was observed, what could have been missed and which questions remain open. Start with a simulated trace, then compare real sessions with and without HDMI connected.
