# Implementing NpcAPI

Upstream CustomNPCsAPI found its implementation by checking for the `customnpcs` mod and loading
`noppes.npcs.api.wrapper.WrapperNpcAPI` through reflection. XenoAPI removes both. The
implementing mod registers itself explicitly instead.

## Registering

```java
public class MyNpcAPI extends NpcAPI {
    // implement every abstract method of xenoapi.npcs.api.NpcAPI
}

// once, early in mod construction:
NpcAPI.setInstance(new MyNpcAPI());
```

`setInstance` rules (from `NpcAPI.java`):

- It may be called **once**. A second call throws `IllegalStateException`.
- `null` throws `IllegalArgumentException`.
- The field is `volatile` and the method is `synchronized`.

## Consuming

```java
if (NpcAPI.IsAvailable()) {
    NpcAPI api = NpcAPI.Instance();
    api.events().register(new MyListener());
}
```

- `IsAvailable()` returns `true` only after `setInstance` has been called.
- `Instance()` returns `null` until then.

## Event bus

`NpcAPI.events()` returns a NeoForge `net.neoforged.bus.api.IEventBus`. The implementation decides
which bus that is and posts the event classes listed in [[Events]] on it.

Note: every event subclasses `CustomNPCsEvent`, which reads `NpcAPI.Instance()` into its `API`
field when it is constructed. Register the implementation before constructing any event.
