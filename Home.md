# XenoAPI

XenoAPI is a fork of [Noppes/CustomNPCsAPI](https://github.com/Noppes/CustomNPCsAPI) ported to
**Minecraft 1.21.1, NeoForge 21.1.248, Java 21**. It is being prepared for use by `xenopixelsmod`.

It contains the **API interfaces and event classes only**. There is no implementation here:
a mod has to implement `NpcAPI` and register it (see [[Implementing NpcAPI]]).

## Status (2026-09-27)

| Item | State |
|---|---|
| Compiles against NeoForge 21.1.248 (`./gradlew build`) | Verified |
| Every changed Minecraft/NeoForge symbol checked with `javap` against the 21.1.248 jars | Verified |
| An `NpcAPI` implementation exists | **No** |
| Events posted/received in game | **Not verified** (no implementation yet) |
| Upstream licence | Upstream publishes **no LICENSE file**; terms not established |

## Pages

- [[Getting Started]]: build the jar and compile against it
- [[Implementing NpcAPI]]: how a mod provides the implementation
- [[Events]]: every event class and whether it can be cancelled
- [[Migrating from CustomNPCsAPI]]: what changed from upstream, and why

## Origin

Forked from upstream branch `master`, commit `e6496d6896ba59f5afb55d1ad128c9b3d1896edf`
(the upstream 1.19.1 update). Upstream history is preserved in this repository.
