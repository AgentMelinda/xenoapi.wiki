# Events

All events extend `xenoapi.npcs.api.event.CustomNPCsEvent`, which extends NeoForge's
`net.neoforged.bus.api.Event`.

Events marked **cancellable** implement `net.neoforged.bus.api.ICancellableEvent`. This replaces
the Forge `@Cancelable` annotation used upstream, and the same classes are cancellable as upstream.
A subclass of a cancellable event is itself cancellable.

| Group | Event | Cancellable |
|---|---|---|
| BlockEvent | EntityFallenUponEvent, InteractEvent, DoorToggleEvent, ExplodedEvent, HarvestedEvent | yes |
| BlockEvent | RedstoneEvent, BreakEvent, RainFillEvent, NeighborChangedEvent, InitEvent, UpdateEvent, ClickedEvent, CollidedEvent, TimerEvent | no |
| CustomGuiEvent | SlotClickEvent | yes |
| CustomGuiEvent | CloseEvent, ButtonEvent, SlotEvent, ScrollEvent, ResizedEvent, OpenedEvent | no |
| DialogEvent (extends NpcEvent) | OpenEvent, OptionEvent | yes |
| DialogEvent | CloseEvent | no |
| ForgeEvent | ForgeEvent, InitEvent, EntityEvent, LevelEvent | yes (see below) |
| HandlerEvent | RecipesLoadedEvent, FactionsLoadedEvent | no |
| ItemEvent | SpawnEvent, TossedEvent, InteractEvent, AttackEvent | yes |
| ItemEvent | InitEvent, UpdateEvent, PickedUpEvent | no |
| NpcEvent | TargetEvent, TargetLostEvent, InteractEvent, MeleeAttackEvent, DamagedEvent | yes |
| NpcEvent | InitEvent, UpdateEvent, DiedEvent, KilledEntityEvent, RangedLaunchedEvent, CollideEvent, TimerEvent | no |
| PlayerEvent | InteractEvent, AttackEvent, BreakEvent, TossEvent, PickUpEvent, DamagedEntityEvent, RangedLaunchedEvent, DiedEvent, DamagedEvent, ChatEvent | yes |
| PlayerEvent | InitEvent, UpdateEvent, ContainerOpen, ContainerClosed, KilledEntityEvent, TimerEvent, LoginEvent, LogoutEvent, LevelUpEvent, KeyPressedEvent, KeyReleasedEvent, FactionUpdateEvent, PlaySoundEvent | no |
| ProjectileEvent | UpdateEvent, ImpactEvent | no |
| QuestEvent | QuestStartEvent | yes |
| QuestEvent | QuestCompletedEvent, QuestTurnedInEvent | no |
| RoleEvent | TransporterUseEvent, TransporterUnlockedEvent, MailmanEvent, FollowerHireEvent, TraderEvent | yes |
| RoleEvent | FollowerFinishedEvent, TradeFailedEvent, BankUnlockedEvent, BankUpgradedEvent | no |
| WorldEvent | ScriptTriggerEvent | no |

## ForgeEvent

`ForgeEvent` wraps a NeoForge event in its `event` field:

- `isCancelable()` returns `event instanceof ICancellableEvent`.
- `isCanceled()` and `setCanceled(..)` delegate to the wrapped event when it is cancellable.
- `setCanceled(true)` on a wrapped event that is not cancellable throws
  `UnsupportedOperationException`. `setCanceled(false)` is a no-op.
- `ForgeEvent.InitEvent` has no NeoForge counterpart. It wraps a private empty `Event`
  subclass, because NeoForge's `Event` is abstract.
- `ForgeEvent.EntityEvent` takes a `net.neoforged.neoforge.event.entity.EntityEvent`.
- `ForgeEvent.LevelEvent` takes a `net.neoforged.neoforge.event.level.LevelEvent`.

In-game posting of any of these events is **not verified**: no implementation exists yet.
