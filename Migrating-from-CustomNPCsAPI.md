# Migrating from CustomNPCsAPI

These are the changes from upstream `Noppes/CustomNPCsAPI` `master` (e6496d6). Each replacement was
checked against the NeoForge 21.1.248 jars (`neoforge-21.1.248-merged.jar`, `bus-8.0.5`,
`loader-4.0.43`).

| Upstream | XenoAPI | Reason |
|---|---|---|
| package `noppes.npcs.api` | `xenoapi.npcs.api` | Fork name. It also avoids a split-package clash with mods that ship `noppes.npcs.api` (CustomNPCs-Unofficial, My NPCs). |
| `net.minecraftforge.eventbus.api.Event` / `IEventBus` | `net.neoforged.bus.api.Event` / `IEventBus` | NeoForge bus |
| `@Cancelable` | `implements ICancellableEvent` | NeoForge has no annotation, only the interface |
| `NpcAPI.IsAvailable()` checks mod `customnpcs` | `true` once `NpcAPI.setInstance` was called | See [[Implementing NpcAPI]] |
| `NpcAPI.Instance()` reflectively loads `WrapperNpcAPI` | returns the registered instance or `null` | Same |
| `ForgeEvent.InitEvent` used `new Event()` | private empty `Event` subclass | `Event` is abstract in NeoForge |
| `ForgeEvent.isCancelable()` delegated to `Event.isCancelable()` | `event instanceof ICancellableEvent` | The method no longer exists on `Event` |
| `ScrollItem.getNbt()` | `getNbt(HolderLookup.Provider)` | 1.21.1 `Component.Serializer.toJson` needs a provider |
| `ScrollItem.create(CompoundTag)` | `create(CompoundTag, HolderLookup.Provider)` | Same, for `fromJson` |
| `Component.EMPTY` (in `ScrollItem`) | `CommonComponents.EMPTY` | Moved in 1.21.1 |
| `PotionEffectType.getMCType(int)` returns `MobEffect` via `Registry.MOB_EFFECT.byId` | returns `Holder<MobEffect>` from an explicit `MobEffects` table | 1.21.1 `MobEffects` has no fixed numeric ids, so `byId(1)` is not Speed. `MobEffectInstance` takes `Holder<MobEffect>`. |
| `PotionEffectType.getMCAllTypes()` returns `List<MobEffect>` | `List<Holder<MobEffect>>` | Same |
| `damagesource.msgId` (NpcEvent/PlayerEvent `DiedEvent`) | `damagesource.getMsgId()` | The field no longer exists. `getMsgId()` returns `type().msgId()`. |

The int constants in `PotionEffectType` are unchanged. Constants 1–32 map to the first 32
`MobEffects` fields in declaration order (Speed … Hero of the Village).

Everything else is a mechanical package rename with no signature changes.
