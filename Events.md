# 📖 HomePlugin Events Documentation

All custom events in **HomePlugin** extend a common base (`OnEventAction`, as referenced) and implement `Cancellable` (unless otherwise noted by implementation).  
They allow other plugins / modules to hook into core lifecycle moments: home operations, spawn operations, RTP, teleport task flow, and TPA requests.

---

## 📑 Table of Contents

- 🔹 [Event Basics](#-event-basics)
- 🔹 [OnHomeCreatedEvent](#onhomecreatedevent)
- 🔹 [OnHomeDeletedEvent](#onhomedeletedevent)
- 🔹 [OnHomeTeleportEvent](#onhometeleportevent)
- 🔹 [OnRtpEvent](#onrtpevent)
- 🔹 [OnSpawnCreatedEvent](#onspawncreatedevent)
- 🔹 [OnSpawnDeletedEvent](#onspawndeletedevent)
- 🔹 [OnSpawnTeleportEvent](#onspawnteleportevent)
- 🔹 [OnTeleportTaskCancelledEvent](#onteleporttaskcancelledevent)
- 🔹 [OnTpaCreatedEvent](#ontpacreatedevent)
- 🔹 [OnTpaAcceptedEvent](#ontpaacceptedevent)
- 🔹 [OnTpaDeniedEvent](#ontpadeniedevent)
- 🔹 [Listener Template](#-listener-template)
- 🔹 [Best Practices](#-best-practices)

---

## 🧱 Event Basics

- All listed events expose:
  - `Player getPlayer()` when contextually relevant (teleport / spawn / home).
  - `boolean isCancelled()` / `void setCancelled(boolean cancelled)` (if cancellable).
  - Additional getters for domain objects (`Location`, `TpaRequest`, etc.).
- Cancelling an event (when supported) should prevent the default action (e.g., teleport, creation, deletion).
- Events are dispatched synchronously unless explicitly stated otherwise (assumed Bukkit main thread).

---

## 🔹 OnHomeCreatedEvent {#onhomecreatedevent}

**Description**  
✨ Fired after a player attempts to create a home (and before final confirm if cancellable).

**Constructor**
```java
OnHomeCreatedEvent(Player player, Location location, String homeName)
```

**Methods**
- 👤 `Player getPlayer()`
- 📍 `Location getLocation()`
- 🏠 `String getHomeName()`
- ✏️ `void setHomeName(String homeName)` (allows renaming during event handling)
- ⛔ `boolean isCancelled()` / `void setCancelled(boolean)`

**Example**
```java
@EventHandler
public void onHomeCreated(OnHomeCreatedEvent event) {
    String home = event.getHomeName();
    if (home.length() > 16) {
        event.setHomeName(home.substring(0, 16));
    }
}
```

---

## 🔹 OnHomeDeletedEvent {#onhomedeletedevent}

**Description**  
🗑️ Fired when a player deletes a home.

**Constructor**
```java
OnHomeDeletedEvent(Player player, Location location, String homeName)
```

**Methods**  
Same accessors as `OnHomeCreatedEvent` (except typically no setter for location).

**Example**
```java
@EventHandler
public void onHomeDeleted(OnHomeDeletedEvent event) {
    event.getPlayer().sendMessage("You removed home: " + event.getHomeName());
}
```

---

## 🔹 OnHomeTeleportEvent {#onhometeleportevent}

**Description**  
🚀 Fired when a player teleports to a home.

**Constructor**
```java
OnHomeTeleportEvent(Player player, Location location, String homeName)
```

**Methods**  
Same pattern as creation event (read access to location & name).

**Example**
```java
@EventHandler
public void onHomeTeleport(OnHomeTeleportEvent event) {
    // Log or apply cooldowns
    Location loc = event.getLocation();
}
```

---

## 🔹 OnRtpEvent {#onrtpevent}

**Description**  
🎲 Fired when a player uses `/rtp` and a random location has been chosen (pre-teleport).

**Constructor**
```java
OnRtpEvent(Player player, Location location)
```

**Methods**
- 👤 `getPlayer()`
- 📍 `getLocation()`
- ⛔ `isCancelled()` / `setCancelled(boolean)`

**Example**
```java
@EventHandler
public void onRtp(OnRtpEvent event) {
    if (event.getLocation().getWorld().getName().equalsIgnoreCase("restricted_world")) {
        event.setCancelled(true);
    }
}
```

---

## 🔹 OnSpawnCreatedEvent {#onspawncreatedevent}

**Description**  
✨ Fired when a spawn point is defined/set.

**Constructor**
```java
OnSpawnCreatedEvent(Player player, Location location)
```

**Methods**  
Inherited: `getPlayer()`, `getLocation()`, and cancellation if applicable.

**Example**
```java
@EventHandler
public void onSpawnCreated(OnSpawnCreatedEvent event) {
    event.getPlayer().sendMessage("Spawn set at: " + event.getLocation().getBlockX() + ", " + event.getLocation().getBlockZ());
}
```

---

## 🔹 OnSpawnDeletedEvent {#onspawndeletedevent}

**Description**  
🗑️ Fired when a spawn is removed.

**Constructor**
```java
OnSpawnDeletedEvent(Player player, Location location)
```

**Methods**  
Inherited.

**Example**
```java
@EventHandler
public void onSpawnDeleted(OnSpawnDeletedEvent event) {
    // Possibly log administrative actions
}
```

---

## 🔹 OnSpawnTeleportEvent {#onspawnteleportevent}

**Description**  
🚀 Fired when a player teleports to spawn.

**Constructor**
```java
OnSpawnTeleportEvent(Player player, Location location)
```

**Methods**  
Inherited.

**Example**
```java
@EventHandler
public void onSpawnTeleport(OnSpawnTeleportEvent event) {
    // Add particles or effects
}
```

---

## 🔹 OnTeleportTaskCancelledEvent {#onteleporttaskcancelledevent}

**Description**  
⛔ Fired when an active delayed teleport task (home or spawn) is cancelled (movement, damage, manual cancel, etc.).

**Constructor**
```java
OnTeleportTaskCancelledEvent(Player player, Location homeLocation, String homeName, Task task)
```

**Methods**
- 📌 `Task getTask()`
- Plus inherited (player, location, cancellation state).

**Example**
```java
@EventHandler
public void onTeleportTaskCancelled(OnTeleportTaskCancelledEvent event) {
    // Maybe re-schedule or notify staff
}
```

---

## 🔹 OnTpaCreatedEvent {#ontpacreatedevent}

**Description**  
📨 Fired when a TPA request is created (sender → target).

**Constructor**
```java
OnTpaCreatedEvent(TpaRequest tpaRequest)
```

**Methods**
- 📨 `TpaRequest getTpaRequest()`
- Inherited cancellable methods (if supported by design).

**Example**
```java
@EventHandler
public void onTpaCreated(OnTpaCreatedEvent event) {
    // Prevent cross-world if policy forbids
}
```

---

## 🔹 OnTpaAcceptedEvent {#ontpaacceptedevent}

**Description**  
✅ Fired when a TPA request is accepted.

**Constructor**
```java
OnTpaAcceptedEvent(TpaRequest tpaRequest)
```

**Methods**
- `getTpaRequest()`
- Inherited event methods.

**Example**
```java
@EventHandler
public void onTpaAccepted(OnTpaAcceptedEvent event) {
    // Track stats or log acceptances
}
```

---

## 🔹 OnTpaDeniedEvent {#ontpadeniedevent}

**Description**  
❌ Fired when a TPA request is denied.

**Constructor**
```java
OnTpaDeniedEvent(TpaRequest tpaRequest)
```

**Methods**
- `getTpaRequest()`

**Example**
```java
@EventHandler
public void onTpaDenied(OnTpaDeniedEvent event) {
    // Optionally message sender with custom formatting
}
```

---

## 🧪 Listener Template

```java
public class HomePluginEventListener implements Listener {

    @EventHandler
    public void onHomeCreated(OnHomeCreatedEvent event) {
        // Custom logic here
    }

    @EventHandler
    public void onRtp(OnRtpEvent event) {
        if (/* some rule */) {
            event.setCancelled(true);
        }
    }

    @EventHandler
    public void onTeleportCancel(OnTeleportTaskCancelledEvent event) {
        // Clean up side effects
    }
}
```

Registration (Bukkit-style):
```java
Bukkit.getPluginManager().registerEvents(new HomePluginEventListener(), yourPluginInstance);
```

---

## ✅ Best Practices

| Goal | Recommendation |
|------|---------------|
| Prevent abuse | Cancel events based on cooldowns or region flags. |
| Mutate names | Use `setHomeName()` early in `OnHomeCreatedEvent`. |
| Performance | Avoid heavy operations directly; dispatch async tasks if needed (not for Bukkit API calls requiring main thread). |
| Logging | Centralize audit logging with a single listener class. |
| Compatibility | Never assume non-null optional fields; validate where appropriate. |

---

Need more detail (e.g. `TpaRequest` structure, event firing order, async safety)? Just ask!