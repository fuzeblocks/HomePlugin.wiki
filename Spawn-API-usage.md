# 🚀 Spawn Managers – `fr.fuzeblocks.homeplugin.spawn.*`

HomePlugin provides two interchangeable backends to manage per-world spawn locations:

| Backend | Manager Class | Package | Best For |
|---------|---------------|---------|----------|
| YAML (file) | `SpawnYMLManager` | `fr.fuzeblocks.homeplugin.spawn.yml` | Simplicity / single server |
| MySQL | `SpawnSQLManager` | `fr.fuzeblocks.homeplugin.spawn.sql` | Networks / multi-instance setups |

Use `HomePlugin.getSpawnManager()` (if exposed) to stay backend-agnostic, or interact directly with a specific implementation.

---

## 📦 YAML SpawnManager (`SpawnYMLManager`)

Manages spawn locations stored in a YAML file.

### Package
```java
package fr.fuzeblocks.homeplugin.spawn.yml;
```

### Constructor
```java
public SpawnYMLManager(File file) {
    this.file = file;
    yaml = YamlConfiguration.loadConfiguration(file);
}
```

### Methods

- `boolean setSpawn(Location location)`  
  Stores (or replaces) the spawn for the world of the provided `Location`.  
  Returns `true` on success.

- `Location getSpawn(World world)`  
  Retrieves the spawn location for the given world.  
  Returns `null` if none is defined.

- `boolean hasSpawn(World world)`  
  Returns `true` if a spawn exists for that world.

- `boolean removeSpawn(World world)`  
  Deletes the stored spawn for the world.  
  Returns `true` if something was removed.

- `boolean isStatus(Player player)`  
  Returns a status flag (delegated to internal status logic).

### YAML Usage Example
```java
File file = new File("plugins/HomePlugin/spawns.yml");
SpawnYMLManager spawnManager = new SpawnYMLManager(file); // Or HomePlugin.getSpawnYMLManager();

// Set spawn
spawnManager.setSpawn(new Location(world, x, y, z, yaw, pitch));

// Retrieve
Location spawnLoc = spawnManager.getSpawn(world);

// Check existence
boolean exists = spawnManager.hasSpawn(world);

// Remove
spawnManager.removeSpawn(world);

// Player status (implementation-specific)
boolean status = spawnManager.isStatus(player);
```

---

## 🗄️ MySQL SpawnManager (`SpawnSQLManager`)

Persists per-world spawn locations in a MySQL database—ideal for multi-server or proxy-based environments.

### Package
```java
package fr.fuzeblocks.homeplugin.spawn.sql;
```

### Methods

- `boolean setSpawn(Location location)`  
  Inserts or updates the spawn row for the `Location`’s world.

- `Location getSpawn(World world)`  
  Returns the spawn `Location` for the world, or `null`.

- `boolean hasSpawn(World world)`  
  Checks whether a spawn record exists.

- `boolean removeSpawn(World world)`  
  Deletes the spawn record. Returns `true` if removed.

- `boolean isStatus(Player player)`  
  Status check (delegated internally).

### MySQL Usage Example
```java
SpawnSQLManager spawnManager = HomePlugin.getSpawnSQLManager();

// Set
spawnManager.setSpawn(new Location(world, x, y, z, yaw, pitch));

// Get
Location spawnLoc = spawnManager.getSpawn(world);

// Exists?
boolean exists = spawnManager.hasSpawn(world);

// Remove
spawnManager.removeSpawn(world);

// Status
boolean status = spawnManager.isStatus(player);
```

---

## 🔁 Shared Behavior & Notes

- Both managers expose the same functional surface.
- Spawns are world-scoped (one spawn per world).
- Removing a spawn reverts behavior to default (e.g., server-level fallback).
- `isStatus(Player)` is implementation-dependent (may relate to permission/state gating).

---

## 🧩 Related Components

- `CacheManager` — May cache spawn for faster retrieval (if integrated).
- `HomePermissionManager` — Unrelated to spawn but part of player location management.
- Events (`fr.fuzeblocks.homeplugin.api.event`) — Hook into changes if spawn events are fired.

---

## ✅ Tips

| Scenario | Recommendation |
|----------|---------------|
| Single server | YAML is sufficient & easy to edit manually. |
| Multi-instance network | Use MySQL and (optionally) Redis cache for sync. |
| Migration YAML → SQL | Iterate over YAML entries and reapply via SQL manager. |
| Missing spawn | Always `hasSpawn(world)` before teleporting. |

---

## 🧪 Example: Safe Teleport Wrapper

```java
public void teleportToSpawn(Player player, World world) {
    var spawnManager = HomePlugin.getSpawnManager(); // Generic abstraction if available
    if (spawnManager.hasSpawn(world)) {
        player.teleport(spawnManager.getSpawn(world));
        player.sendMessage("Teleported to world spawn.");
    } else {
        player.sendMessage("No spawn set for this world.");
    }
}
```

---

Let me know if you’d like an additional section on migration, event hooks, or internal schema details for the MySQL backend.