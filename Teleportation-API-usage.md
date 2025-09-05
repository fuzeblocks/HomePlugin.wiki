# 🚀 Teleportation System – `fr.fuzeblocks.homeplugin.task.TeleportationManager` & `CancelTask`

This document explains how HomePlugin handles delayed teleportation to homes and spawn, how tasks are tracked, and how to safely cancel an in‑progress teleport.

---

## 🧩 Components Overview

| Component | Role |
|-----------|------|
| `TeleportationManager` | Starts teleport tasks (home or spawn) and sends initial feedback to the player. |
| `TaskManager` | Owns the actual scheduled Bukkit tasks (countdown / title / final teleport) and player status state. |
| `TaskSaveUtils` | Registry: maps a player (or UUID) to its active `TaskManager` instance. |
| `CancelTask` | Static utility to cancel an active teleport safely. |
| `OnTeleportTaskCancelledEvent` | Custom event fired before finalizing cancellation (allows external interception). |
| `TeleportTaskException` | Thrown when cancellation logic encounters invalid / already-null internal tasks. |
| `StatusManager` | Underlying system for marking a player as “teleporting” vs normal. |

---

## 🧭 Teleportation Flow (High-Level)

1. Player runs a command (e.g. `/home <name>` or `/spawn`).
2. Command handler calls the appropriate method in `TeleportationManager`:
   - `teleportPlayerToHome(player, homeName)`
   - `teleportPlayerToSpawn(player)`
3. A message is sent to the player (home or spawn teleport initiation).
4. A `TaskManager` instance is created (countdown / titles / final teleport logic).
5. The instance is stored via `TaskSaveUtils`.
6. Player status is updated (e.g., flagged as teleporting).
7. After delay, final teleport executes (unless cancelled).
8. Registry entry is cleaned (on success or cancellation).

---

## 📦 Class: `TeleportationManager`

### Responsibility
Starts teleportation tasks (home or spawn) and provides initial messaging. It does NOT itself handle the internal countdown or cancellation; that is delegated to `TaskManager`.

### Key Methods

| Method | Description |
|--------|-------------|
| `teleportPlayerToHome(Player player, String homeName)` | Initiates teleport to a specific home; sends start message, creates and registers a task. |
| `teleportPlayerToSpawn(Player player)` | Initiates teleport to the configured spawn; similar logic to home teleport. |
| (Internal) `sendHomeTeleportMessage(Player)` | Feedback message before countdown begins. |
| (Internal) `sendSpawnTeleportMessage(Player)` | Feedback message specific to spawn teleports. |

### Typical Internal Steps (Pseudo-Sequence)
```
1. Validate target (home exists / spawn available).
2. Send initiation message.
3. Construct TaskManager with target Location.
4. Register TaskManager in TaskSaveUtils.
5. Mark player status (teleporting).
6. Start countdown + title updates (TaskManager handles scheduling).
```

---

## 🛎 Messaging

Two distinct message senders:
- `sendHomeTeleportMessage(player)` – e.g. “Teleportation to home <name> starting...”
- `sendSpawnTeleportMessage(player)` – e.g. “Teleportation to spawn starting...”

(Exact messages depend on language/locale system.)

---

## 🧵 Task Tracking: `TaskSaveUtils`

- Stores active teleport tasks for lookup and cancellation.
- Lookup pattern:
  ```java
  TaskManager taskManager = TaskSaveUtils.getTaskManagerInstance(player);
  ```
- Must be cleaned when:
  - Teleport completes.
  - Teleport is cancelled (handled as part of `CancelTask` or internally in `TaskManager`).

---

## ⛔ Cancelling Teleports with `CancelTask`

### Class: `CancelTask`

Method:
```java
cancelTeleportTask(TaskManager taskManager)
```

### Cancellation Logic (Expanded)

| Step | Action |
|------|--------|
| 1 | Verify `taskManager != null`; otherwise ignore or log. |
| 2 | Resolve associated `Player`. |
| 3 | Fire `OnTeleportTaskCancelledEvent` (allows other plugins to veto). |
| 4 | If event NOT cancelled → call `taskManager.cancelTeleportTask()`. |
| 5 | Inside `TaskManager.cancelTeleportTask()` → cancel scheduled Bukkit tasks (`teleportTask`, `titleTask`), reset title/status, send cancellation message. |
| 6 | Remove the task from `TaskSaveUtils`. |
| 7 | Catch `TeleportTaskException` if tasks were already null / invalid. |

### Example Cancellation Code

```java
Player player = ...;
TaskManager taskManager = TaskSaveUtils.getTaskManagerInstance(player);

if (taskManager != null) {
    CancelTask.cancelTeleportTask(taskManager);
} else {
    player.sendMessage("No active teleport to cancel.");
}
```

---

## 🧪 Practical Usage Examples

### Start Teleport to Home
```java
public void handleHomeCommand(Player player, String homeName) {
    TeleportationManager teleportationManager = /* obtain instance */;
    teleportationManager.teleportPlayerToHome(player, homeName);
}
```

### Start Teleport to Spawn
```java
public void handleSpawnCommand(Player player) {
    TeleportationManager teleportationManager = /* obtain instance */;
    teleportationManager.teleportPlayerToSpawn(player);
}
```

### Cancel on Movement / Damage Listener
```java
@EventHandler
public void onPlayerMove(PlayerMoveEvent event) {
    if (/* moved far enough to cancel */) {
        TaskManager tm = TaskSaveUtils.getTaskManagerInstance(event.getPlayer());
        if (tm != null) {
            CancelTask.cancelTeleportTask(tm);
        }
    }
}
```

---

## 🔔 Events

### `OnTeleportTaskCancelledEvent`
- Fired before final cancellation.
- If another plugin cancels this event, teleport cancellation is aborted.
- Use cases:
  - Protection plugins enforcing forced teleport.
  - Logging / auditing integrations.

---

## 🧱 `TaskManager.cancelTeleportTask()` Responsibilities (Conceptual)

| Action | Purpose |
|--------|---------|
| Cancel internal Bukkit scheduled tasks | Stops countdown & visual/title updates. |
| Reset player status | Clear teleporting flag via `StatusManager`. |
| Clear titles/action bars | Prevent lingering UI elements. |
| Send cancellation message | Inform player what happened. |
| Clean registry entry | Prevent memory leaks / stale references. |

---

## 🛑 Exception Handling

| Exception | Cause | Handling |
|-----------|-------|----------|
| `TeleportTaskException` | Attempt to cancel when underlying tasks are null or already cancelled | Logged / caught; safe to ignore functionally. |

---

## 🧬 Status Handling

- `StatusManager` (indirectly accessed via `TaskManager`) marks a player as teleporting to prevent duplicate task creation or conflicting actions.
- Always rely on existing API rather than manually toggling status.

---

## 🧠 Best Practices

| Practice | Benefit |
|----------|---------|
| Check for existing `TaskManager` before starting a new teleport | Avoid duplicate countdowns. |
| Centralize cancellation triggers (move, damage, command) | Consistent UX. |
| Always remove registry entries on completion/cancellation | Prevent memory retention. |
| Respect the cancellation event | Allow interoperability with other extensions. |
| Localize messages through the language system | Consistent multi-lingual support. |

---

## 🩹 Troubleshooting

| Symptom | Possible Cause | Fix |
|---------|----------------|-----|
| Player never teleports | Task cancelled by movement/damage | Notify player; consider grace distance. |
| “TeleportTask is null” (during cancel) | Underlying task already finished | Wrap with null checks; ignore. |
| Multiple cancellation messages | Cancellation called twice | Guard with a “cancelled” flag in `TaskManager` (if not already). |
| Tasks not removed from registry | Exception before cleanup | Ensure finally/defensive removal logic. |

---

## 🔗 Related Systems

- `CacheManager` (home/spawn retrieval)
- `HomePermissionManager` (home creation limits; not directly teleport but related)
- Language / message system (`/lang` command)
- Custom events package (`fr.fuzeblocks.homeplugin.api.event`)

---

## ✅ Summary

The teleportation system is a layered approach:
- `TeleportationManager` starts tasks.
- `TaskManager` executes delayed logic and owns scheduled tasks.
- `TaskSaveUtils` tracks active teleports.
- `CancelTask` safely interrupts via event and cleanup sequence.

Use these APIs to integrate movement restrictions, custom cancellation conditions, or analytics around teleport behavior.

---

Need a sequence diagram or deeper dive into `TaskManager` internals? Just ask!