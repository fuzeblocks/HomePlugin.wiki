```markdown
# 📖 HomePlugin Events Documentation

This page describes all available events in the **HomePlugin**.  
All events inherit from the `OnEventAction` class and implement `Cancellable`.

```
---
## 📑 Table of Contents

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
## 🔹 OnHomeCreatedEvent {#onhomecreatedevent}
---

**Description**  
✨ Triggered when a player creates a home.

**Constructors**  
```java
OnHomeCreatedEvent(Player player, Location location, String homeName)
````

**Methods**

* 👤 `getPlayer()` → Returns the player.
* 📍 `getLocation()` → Returns the home location.
* 🏠 `getHomeName()` → Returns the home name.
* ✏️ `setHomeName(String homeName)` → Sets the home name.
* ⛔ `isCancelled()` / `setCancelled(boolean)`

**Example**

```java
@EventHandler
public void onHomeCreated(OnHomeCreatedEvent event) {
    Player p = event.getPlayer();
    String home = event.getHomeName();
    Location loc = event.getLocation();
}
```

---

## 🔹 OnHomeDeletedEvent {#onhomedeletedevent}

**Description**
🗑️ Triggered when a player deletes a home.

**Constructors**

```java
OnHomeDeletedEvent(Player player, Location location, String homeName)
```

**Methods**
Same as `OnHomeCreatedEvent`.

**Example**

```java
@EventHandler
public void onHomeDeleted(OnHomeDeletedEvent event) {
    Player p = event.getPlayer();
    String home = event.getHomeName();
}
```

---

## 🔹 OnHomeTeleportEvent {#onhometeleportevent}

**Description**
🚀 Triggered when a player teleports to a home.

**Constructors**

```java
OnHomeTeleportEvent(Player player, Location location, String homeName)
```

**Methods**
Same as `OnHomeCreatedEvent`.

**Example**

```java
@EventHandler
public void onHomeTeleport(OnHomeTeleportEvent event) {
    Player p = event.getPlayer();
    Location loc = event.getLocation();
}
```

---

## 🔹 OnRtpEvent {#onrtpevent}

**Description**
🎲 Triggered when a player uses `/rtp`.

**Constructors**

```java
OnRtpEvent(Player player, Location location)
```

**Methods**

* 👤 `getPlayer()`
* 📍 `getLocation()`
* ⛔ `isCancelled()` / `setCancelled(boolean)`

**Example**

```java
@EventHandler
public void onRtp(OnRtpEvent event) {
    Player p = event.getPlayer();
    Location loc = event.getLocation();
}
```

---

## 🔹 OnSpawnCreatedEvent {#onspawncreatedevent}

**Description**
✨ Triggered when a spawn is set.

**Constructors**

```java
OnSpawnCreatedEvent(Player player, Location location)
```

**Methods**
Inherited from `OnEventAction`.

**Example**

```java
@EventHandler
public void onSpawnCreated(OnSpawnCreatedEvent event) {
    Player p = event.getPlayer();
    Location loc = event.getLocation();
}
```

---

## 🔹 OnSpawnDeletedEvent {#onspawndeletedevent}

**Description**
🗑️ Triggered when a spawn is deleted.

**Constructors**

```java
OnSpawnDeletedEvent(Player player, Location location)
```

**Methods**
Inherited from `OnEventAction`.

**Example**

```java
@EventHandler
public void onSpawnDeleted(OnSpawnDeletedEvent event) {
    Player p = event.getPlayer();
    Location loc = event.getLocation();
}
```

---

## 🔹 OnSpawnTeleportEvent {#onspawnteleportevent}

**Description**
🚀 Triggered when a player teleports to spawn.

**Constructors**

```java
OnSpawnTeleportEvent(Player player, Location location)
```

**Methods**
Inherited from `OnEventAction`.

**Example**

```java
@EventHandler
public void onSpawnTeleport(OnSpawnTeleportEvent event) {
    Player p = event.getPlayer();
    Location loc = event.getLocation();
}
```

---

## 🔹 OnTeleportTaskCancelledEvent {#onteleporttaskcancelledevent}

**Description**
⛔ Triggered when a teleport task is cancelled.

**Constructors**

```java
OnTeleportTaskCancelledEvent(Player player, Location homelocation, String homeName, Task task)
```

**Methods**

* 📌 `getTask()` → Returns the cancelled task.
* Inherited from `OnEventAction`.

**Example**

```java
@EventHandler
public void onTeleportTaskCancelled(OnTeleportTaskCancelledEvent event) {
    Task t = event.getTask();
}
```

---

## 🔹 OnTpaCreatedEvent {#ontpacreatedevent}

**Description**
📨 Triggered when a TPA request is created.

**Constructors**

```java
OnTpaCreatedEvent(TpaRequest tpaRequest)
```

**Methods**

* 📨 `getTpaRequest()` → Returns the request.
* Inherited from `OnEventAction`.

**Example**

```java
@EventHandler
public void onTpaCreated(OnTpaCreatedEvent event) {
    TpaRequest req = event.getTpaRequest();
}
```

---

## 🔹 OnTpaAcceptedEvent {#ontpaacceptedevent}

**Description**
✅ Triggered when a TPA request is accepted.

**Constructors**

```java
OnTpaAcceptedEvent(TpaRequest tpaRequest)
```

**Methods**

* 📨 `getTpaRequest()`
* Inherited from `OnEventAction`.

**Example**

```java
@EventHandler
public void onTpaAccepted(OnTpaAcceptedEvent event) {
    TpaRequest req = event.getTpaRequest();
}
```

---

## 🔹 OnTpaDeniedEvent {#ontpadeniedevent}

**Description**
❌ Triggered when a TPA request is denied.

**Constructors**

```java
OnTpaDeniedEvent(TpaRequest tpaRequest)
```

**Methods**

* 📨 `getTpaRequest()`
* Inherited from `OnEventAction`.

**Example**

```java
@EventHandler
public void onTpaDenied(OnTpaDeniedEvent event) {
    TpaRequest req = event.getTpaRequest();
}
```
