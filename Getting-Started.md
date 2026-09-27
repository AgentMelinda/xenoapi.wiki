# Getting Started

## Requirements

- Java 21
- The Gradle wrapper in the repository (Gradle 8.8)
- NeoForge 21.1.248 (resolved automatically by ModDevGradle 2.0.143)

## Build

```
git clone https://github.com/AgentMelinda/xenoapi.git
cd xenoapi
./gradlew build
```

Output:

- `build/libs/xenoapi-1.21.1-0.1.0.jar` (classes)
- `build/libs/xenoapi-1.21.1-0.1.0-sources.jar`

This is a **plain library jar, not a mod**. It has no `neoforge.mods.toml`.

## Compiling against it

No Maven repository is published. In a NeoForge 1.21.1 project, reference the built jar directly:

```groovy
dependencies {
    compileOnly files('libs/xenoapi-1.21.1-0.1.0.jar')
}
```

The mod that ships the implementation must also make the classes available at runtime. For
example, it can embed them in its own jar. That setup has **not** been built or tested yet.

## Package layout

All classes are under `xenoapi.npcs.api`:

| Package | Contents |
|---|---|
| `xenoapi.npcs.api` | `NpcAPI`, `IWorld`, `IPos`, `INbt`, `IContainer`, `IDamageSource`, scoreboard/timer interfaces |
| `.block` | `IBlock`, scripted block/door, fluid container, text plane |
| `.constants` | int constants: `PotionEffectType`, `EntitiesType`, `JobType`, `RoleType`, … |
| `.entity` (+ `.data`, `.data.role`) | `IEntity`, `IEntityLiving`, `IPlayer`, `ICustomNpc`, NPC data and role/job interfaces |
| `.event` | event classes, see [[Events]] |
| `.function` (+ `.gui`) | functional interfaces for custom GUI callbacks |
| `.gui` | custom GUI component interfaces and `ScrollItem` |
| `.handler` (+ `.data`) | faction, quest, dialog, recipe, clone handlers and their data |
| `.item` | `IItemStack` and scripted/armor/block/book item interfaces |
