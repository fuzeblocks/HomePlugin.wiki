# 📖 HomePlugin Event API

HomePlugin exposes a small, focused set of Bukkit events so other plugins can participate in key lifecycle moments: home management, spawn management, RTP selection, delayed teleports, and TPA flow.

- All events extend a shared base (`OnEventAction`) and are cancellable unless noted by the implementation.
- Events are fired synchronously on the Bukkit main thread unless stated otherwise.
- When an event is cancellable, cancelling it prevents the default action (for example, blocking a teleport or creation).

> All events live in the shared `core` module, under `fr.fuzeblocks.homeplugin.core.event`. This package is identical whether the server is running the `legacy` (Spigot 1.20.4) or `modern` (Paper) build.
>
> Source: [`core/src/main/java/fr/fuzeblocks/homeplugin/core/event`](https://github.com/fuzeblocks/HomePlugin/tree/main/core/src/main/java/fr/fuzeblocks/homeplugin/core/event)

```java
import fr.fuzeblocks.homeplugin.core.event.*;
```

---

## Table of Contents

- Overview
  - [Common Event API](#common-event-api)
  - [Threading & Dispatch](#threading--dispatch)
- Event Reference
  - [OnHomeCreatedEvent](#onhomecreatedevent)
  - [OnHomeDeletedEvent](#onhomedeletedevent)
  - [OnHomeTeleportEvent](#onhometeleportevent)
  - [OnRtpEvent](#onrtpevent)
  - [OnSpawnCreatedEvent](#onspawncreatedevent)
  - [OnSpawnDeletedEvent](#onspawndeletedevent)
  - [OnSpawnTeleportEvent](#onspawnteleportevent)
  - [OnTeleportTaskCancelledEvent](#onteleporttaskcancelledevent)
  - [OnTpaCreatedEvent](#ontpacreatedevent)
  - [OnTpaAcceptedEvent](#ontpaacceptedevent)
  - [OnTpaDeniedEvent](#ontpadeniedevent)
- [Listener Quickstart](#listener-quickstart)
- [Best Practices](#best-practices)

---

## Common Event API

Unless otherwise noted, events expose:
- `Player getPlayer()` when relevant (home/spawn/teleport contexts).
- `boolean isCancelled()` / `void setCancelled(boolean)`.
- Accessors for related domain data (`Location`, home name, `TpaRequest`, `Task`, etc.).

Cancellation semantics:
- If supported for an event, calling `setCancelled(true)` prevents HomePlugin's default behavior for that action.

## Threading & Dispatch

- Events are dispatched synchronously (Bukkit main thread) unless explicitly documented otherwise.
- Avoid performing heavy or blocking work in handlers; offload to async when safe (never call Bukkit-only APIs off the main thread).

---

## OnHomeCreatedEvent

Fired when a player attempts to create a home, before the action is finalized.

Package: `fr.fuzeblocks.homeplugin.core.event`

Constructor
```java
OnHomeCreatedEvent(Player player, Location location, String homeName)
```

API
- `Player getPlayer()`
- `Location getLocation()`
- `String getHomeName()`
- `void setHomeName(String homeName)` — mutate the home name before creation
- `boolean isCancelled()` / `void setCancelled(boolean)`

Example
```java
import fr.fuzeblocks.homeplugin.core.event.OnHomeCreatedEvent;

@EventHandler
public void onHomeCreated(OnHomeCreatedEvent event) {
    String name = event.getHomeName();
    if (name.length() > 16) {
        event.setHomeName(name.substring(0, 16));
    }
}
```

---

## OnHomeDeletedEvent

Fired when a player deletes a home.

Package: `fr.fuzeblocks.homeplugin.core.event`

Constructor
```java
OnHomeDeletedEvent(Player player, Location location, String homeName)
```

API
- `Player getPlayer()`
- `Location getLocation()`
- `String getHomeName()`
- `boolean isCancelled()` / `void setCancelled(boolean)`

Example
```java
import fr.fuzeblocks.homeplugin.core.event.OnHomeDeletedEvent;

@EventHandler
public void onHomeDeleted(OnHomeDeletedEvent event) {
    event.getPlayer().sendMessage("You removed home: " + event.getHomeName());
}
```

---

## OnHomeTeleportEvent

Fired when a player teleports to a home.

Package: `fr.fuzeblocks.homeplugin.core.event`

Constructor
```java
OnHomeTeleportEvent(Player player, Location location, String homeName)
```

API
- `Player getPlayer()`
- `Location getLocation()`
- `String getHomeName()`
- `boolean isCancelled()` / `void setCancelled(boolean)`

Example
```java
import fr.fuzeblocks.homeplugin.core.event.OnHomeTeleportEvent;

@EventHandler
public void onHomeTeleport(OnHomeTeleportEvent event) {
    // e.g., apply cooldowns or audit logging
    Location loc = event.getLocation();
}
```

---

## OnRtpEvent

Fired when a player runs `/rtp` and a random location has been selected (pre-teleport).

Package: `fr.fuzeblocks.homeplugin.core.event`

Constructor
```java
OnRtpEvent(Player player, Location location)
```

API
- `Player getPlayer()`
- `Location getLocation()`
- `boolean isCancelled()` / `void setCancelled(boolean)`

Example
```java
import fr.fuzeblocks.homeplugin.core.event.OnRtpEvent;

@EventHandler
public void onRtp(OnRtpEvent event) {
    if (event.getLocation().getWorld().getName().equalsIgnoreCase("restricted_world")) {
        event.setCancelled(true);
    }
}
```

---

## OnSpawnCreatedEvent

Fired when a spawn point is defined/set.

Package: `fr.fuzeblocks.homeplugin.core.event`

Constructor
```java
OnSpawnCreatedEvent(Player player, Location location)
```

API
- `Player getPlayer()`
- `Location getLocation()`
- `boolean isCancelled()` / `void setCancelled(boolean)`

Example
```java
import fr.fuzeblocks.homeplugin.core.event.OnSpawnCreatedEvent;

@EventHandler
public void onSpawnCreated(OnSpawnCreatedEvent event) {
    event.getPlayer().sendMessage(
        "Spawn set at X: " + event.getLocation().getBlockX() +
        " Z: " + event.getLocation().getBlockZ()
    );
}
```

---

## OnSpawnDeletedEvent

Fired when a spawn is removed.

Package: `fr.fuzeblocks.homeplugin.core.event`

Constructor
```java
OnSpawnDeletedEvent(Player player, Location location)
```

API
- `Player getPlayer()`
- `Location getLocation()`
- `boolean isCancelled()` / `void setCancelled(boolean)`

Example
```java
import fr.fuzeblocks.homeplugin.core.event.OnSpawnDeletedEvent;

@EventHandler
public void onSpawnDeleted(OnSpawnDeletedEvent event) {
    // Optionally audit admin actions
}
```

---

## OnSpawnTeleportEvent

Fired when a player teleports to spawn.

Package: `fr.fuzeblocks.homeplugin.core.event`

Constructor
```java
OnSpawnTeleportEvent(Player player, Location location)
```

API
- `Player getPlayer()`
- `Location getLocation()`
- `boolean isCancelled()` / `void setCancelled(boolean)`

Example
```java
import fr.fuzeblocks.homeplugin.core.event.OnSpawnTeleportEvent;

@EventHandler
public void onSpawnTeleport(OnSpawnTeleportEvent event) {
    // Add effects, particles, or messages
}
```

---

## OnTeleportTaskCancelledEvent

Fired when a delayed teleport task (home/spawn) is cancelled (e.g., movement, damage, manual cancel).

Package: `fr.fuzeblocks.homeplugin.core.event`

Constructor
```java
OnTeleportTaskCancelledEvent(Player player, Location homeLocation, String homeName, Task task)
```

API
- `Player getPlayer()`
- `Location getLocation()`
- `String getHomeName()`
- `Task getTask()`
- `boolean isCancelled()` / `void setCancelled(boolean)`

Example
```java
import fr.fuzeblocks.homeplugin.core.event.OnTeleportTaskCancelledEvent;

@EventHandler
public void onTeleportTaskCancelled(OnTeleportTaskCancelledEvent event) {
    // Re-schedule, clean up state, or notify staff
}
```

---

## OnTpaCreatedEvent

Fired when a TPA request (sender → target) is created.

Package: `fr.fuzeblocks.homeplugin.core.event`

Constructor
```java
OnTpaCreatedEvent(TpaRequest tpaRequest)
```

API
- `TpaRequest getTpaRequest()`
- `boolean isCancelled()` / `void setCancelled(boolean)`

Example
```java
import fr.fuzeblocks.homeplugin.core.event.OnTpaCreatedEvent;

@EventHandler
public void onTpaCreated(OnTpaCreatedEvent event) {
    // e.g., block cross-world requests per policy
}
```

---

## OnTpaAcceptedEvent

Fired when a TPA request is accepted.

Package: `fr.fuzeblocks.homeplugin.core.event`

Constructor
```java
OnTpaAcceptedEvent(TpaRequest tpaRequest)
```

API
- `TpaRequest getTpaRequest()`
- `boolean isCancelled()` / `void setCancelled(boolean)`

Example
```java
import fr.fuzeblocks.homeplugin.core.event.OnTpaAcceptedEvent;

@EventHandler
public void onTpaAccepted(OnTpaAcceptedEvent event) {
    // Track stats or analytics
}
```

---

## OnTpaDeniedEvent

Fired when a TPA request is denied.

Package: `fr.fuzeblocks.homeplugin.core.event`

Constructor
```java
OnTpaDeniedEvent(TpaRequest tpaRequest)
```

API
- `TpaRequest getTpaRequest()`
- `boolean isCancelled()` / `void setCancelled(boolean)`  // if supported

Example
```java
import fr.fuzeblocks.homeplugin.core.event.OnTpaDeniedEvent;

@EventHandler
public void onTpaDenied(OnTpaDeniedEvent event) {
    // Custom notify the sender, apply policy, etc.
}
```

---

## Listener Quickstart

```java
import fr.fuzeblocks.homeplugin.core.event.OnHomeCreatedEvent;
import fr.fuzeblocks.homeplugin.core.event.OnRtpEvent;
import fr.fuzeblocks.homeplugin.core.event.OnTeleportTaskCancelledEvent;
import org.bukkit.event.EventHandler;
import org.bukkit.event.Listener;

public final class HomePluginEventListener implements Listener {

    @EventHandler
    public void onHomeCreated(OnHomeCreatedEvent event) {
        // Your custom logic here
    }

    @EventHandler
    public void onRtp(OnRtpEvent event) {
        // Example rule-based cancel
        // if (shouldBlock(event)) event.setCancelled(true);
    }

    @EventHandler
    public void onTeleportCancel(OnTeleportTaskCancelledEvent event) {
        // Clean up side effects
    }
}
```

Registering with Bukkit:
```java
Bukkit.getPluginManager().registerEvents(new HomePluginEventListener(), yourPluginInstance);
```

---

## Best Practices

- Prevent abuse: enforce cooldowns, region flags, or world restrictions via cancellable events.
- Mutations: if you need to adjust the home name, call `setHomeName()` during `OnHomeCreatedEvent`.
- Performance: do not block the main thread; offload heavy work to async tasks when safe (never call Bukkit-only APIs off-thread).
- Logging: centralize audit logging in a single listener or dedicated service.
- Null-safety: treat optional data as nullable; validate before use.

---

Need deeper details (e.g., `TpaRequest` shape, event firing order, or thread-safety guarantees)? Open an issue or ask and we'll expand this doc.