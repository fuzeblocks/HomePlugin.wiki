# Documentation for `fr.fuzeblocks.homeplugin.task.TeleportationManager`

`TeleportationManager` is a utility class that manages the initiation of teleportation tasks for players to their homes or to the spawn point.

---

## Description

This class provides static methods to start teleportation processes for players with appropriate messaging, task scheduling, and status management. It acts as a high-level interface wrapping `TaskManager` functionality and handles task registration in `TaskSaveUtils`.

---

## Methods

### `public static void teleportPlayerToHome(Player player, String homeName)`

- Starts a teleportation task to the specified home for the given player.
- Sends a teleport start message to the player including the home name.
- Retrieves the home location via `HomePlugin.getHomeManager()`.
- Creates a new `TaskManager` configured for home teleportation.
- Starts the teleport task and sets player status to teleporting.
- Registers the task in `TaskSaveUtils` for tracking.

**Parameters:**

- `player` — the player to teleport.
- `homeName` — the name of the home to teleport to.

---

### `public static void teleportPlayerToSpawn(Player player)`

- Starts a teleportation task to the spawn location for the given player.
- Sends a teleport start message for spawn to the player.
- Creates a new `TaskManager` configured for spawn teleportation.
- Starts the teleport task and sets player status to teleporting.
- Registers the task in `TaskSaveUtils`.

**Parameters:**

- `player` — the player to teleport.

---

### `private static void sendHomeTeleportMessage(Player player, String homeName)`

- Sends a localized message to the player indicating the start of teleportation to a home.
- Message is prefixed by the translation of `Language.Start-of-teleportation` key.

**Parameters:**

- `player` — the player to notify.
- `homeName` — the home name included in the message.

---

### `private static void sendSpawnTeleportMessage(Player player)`

- Sends a localized message to the player indicating the start of teleportation to spawn.
- Uses the translation key `Language.Start-of-teleportation-for-spawn`.

**Parameters:**

- `player` — the player to notify.

---

### `private static void setTaskManagerInstance(Player player, TaskManager taskManager)`

- Registers the `TaskManager` instance for the player in `TaskSaveUtils`.

**Parameters:**

- `player` — the player associated with the task.
- `taskManager` — the task manager instance to register.

---

## Usage Example

```java
// Teleport a player to a home called "myHome"
TeleportationManager.teleportPlayerToHome(player, "myHome");

// Teleport a player to spawn
TeleportationManager.teleportPlayerToSpawn(player);
````

---

## Notes

* This class does not handle teleport task cancellation or status checks; these are managed separately.
* Relies on `HomePlugin` API to get home locations and language strings.
* Interacts closely with `TaskManager` and `TaskSaveUtils` for task lifecycle and tracking.

```
