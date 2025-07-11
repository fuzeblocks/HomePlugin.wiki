# Documentation for `fr.fuzeblocks.homeplugin.task.TeleportationManager` and `CancelTask`

---

## `TeleportationManager`

**Responsibility:**  
Manages starting teleportation tasks for players to a home or to spawn, including sending messages and tracking tasks.

### Main methods:

- `teleportPlayerToHome(Player player, String homeName)`  
  Initiates teleportation to a specified home by sending a message, creating and starting a `TaskManager` task, and updating the player’s status.

- `teleportPlayerToSpawn(Player player)`  
  Initiates teleportation to the spawn with similar logic.

### Messages sent:

- `sendHomeTeleportMessage`: sends a custom message for home teleportation.
- `sendSpawnTeleportMessage`: sends a message for spawn teleportation.

### Task management:

- Registers `TaskManager` instances in `TaskSaveUtils` for tracking.

---

## Cancelling an ongoing teleport with `CancelTask`

The `CancelTask` class handles cancelling ongoing teleportation tasks.

### How `cancelTeleportTask(TaskManager taskManager)` works:

- Checks that the task manager is not null.
- Retrieves the player linked to the task.
- Calls the `OnTeleportTaskCancelledEvent` event, allowing other plugins or listeners to cancel or prevent the cancellation.
- If the event is not cancelled, calls `cancelTeleportTask()` on `TaskManager`, which:
  - Cancels the scheduled Bukkit tasks (`teleportTask` and `titleTask`).
  - Resets the player’s title and status.
  - Sends a cancellation message to the player.
- Removes the `TaskManager` instance for the player from `TaskSaveUtils`.
- Handles `TeleportTaskException` if the task is already cancelled or non-existent.

### Usage:

To cancel an ongoing teleport:

1. Retrieve the `TaskManager` instance via `TaskSaveUtils.getTaskManagerInstance(player)`.
2. Call `CancelTask.cancelTeleportTask(taskManager)`.

---

## Practical example

```java
Player player = ...;
TaskManager taskManager = TaskSaveUtils.getTaskManagerInstance(player);

if (taskManager != null) {
    CancelTask.cancelTeleportTask(taskManager);
}
````

This code properly interrupts the teleportation, notifies the player, triggers the cancellation event, and cleans up related data.

---

## Notes

* The system uses custom Bukkit events to allow integration with other plugins.
* Player status management is handled via `StatusManager` through `TaskManager`.
* Cancellation messaging and logic are implemented inside `TaskManager.cancelTeleportTask()`.

```
