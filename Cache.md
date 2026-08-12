# 🧠 CacheManager – HomePlugin API

The `CacheManager` centralizes in-memory (local) and optional Redis-backed storage for core runtime data:

- 🏠 Player Homes  
- 📍 Global Spawn  
- 🔄 TPA (teleport request) sessions  
- 🎲 RTP (random teleport) cooldown / request tracking *(introduced in 0.8)*  

It abstracts the backend so the plugin (and your code) can interact with a unified API regardless of whether **Redis** is enabled or the plugin is running in **local-only** mode.

> `CacheManager` lives in the shared `core` module (`fr.fuzeblocks.homeplugin.core.cache`), so it's available identically whether the server is running the `legacy` (Spigot 1.20.4) or `modern` (Paper) build.

CacheManager class [see](https://github.com/fuzeblocks/HomePlugin/blob/main/core/src/main/java/fr/fuzeblocks/homeplugin/core/cache/CacheManager.java)

```java
import fr.fuzeblocks.homeplugin.core.cache.CacheManager;
```

---

## ✨ Key Responsibilities

| Domain | Purpose | Backed By |
|--------|---------|-----------|
| Homes | Fast read access & synchronization of player home definitions | Local map or Redis Hash/Keys |
| Spawn | Single global spawn reference | Local or Redis |
| TPA Requests | Track pending player-to-player teleport requests | Local or Redis |
| RTP Cooldowns | Store last RTP usage timestamps | Local or Redis |

---

## 🧰 Methods Overview

### 🔹 TPA Requests

| Method | Description |
|--------|-------------|
| `addTpaRequest(UUID sender, UUID target)` | Registers a TPA request from `sender` to `target`. |
| `hasTpaRequest(UUID sender, UUID target)` | Checks if a specific sender → target request exists. |
| `removeTpaRequest(UUID sender, UUID target)` | Removes a stored request. |
| `getTargetWithSender(UUID sender)` | Gets the target UUID for a sender (or `null`). |
| `hasIncomingTpa(UUID target)` | Returns true if any sender has targeted this player. |
| `getSenderForTarget(UUID target)` | Returns the sender for a given target (single-entry model). |
| `getTpaTarget(UUID senderId)` | Alias for retrieving the target tied to a sender. |
| `getAllTpaSenders()` | Returns all UUIDs currently holding outgoing TPA requests. |

### 🔹 Homes

| Method | Description |
|--------|-------------|
| `addHome(UUID playerId, String homeName, Location location)` | Adds or updates a player's home. |
| `removeHome(UUID playerId, String homeName)` | Deletes one home. |
| `relocateHome(UUID playerId, String homeName, Location newLocation)` | Relocate the home |
| `getHomes(UUID playerId)` | Returns a map of all homes (`name → Location`). |
| `clearHomes(UUID playerId)` | Removes all homes for that player. |
| `clearAllHomes()` | Purges all cached homes (use cautiously). |
| `loadAllHomesToCache(Player player)` | Bulk-loads persisted homes for a player into cache. |

### 🔹 Spawn

| Method | Description |
|--------|-------------|
| `setSpawn(Location location)` | Sets the global spawn. |
| `getSpawn()` | Retrieves the global spawn (may be `null`). |
| `clearSpawn()` | Removes the spawn entry. |

### 🔹 RTP (Random Teleport)

| Method | Description |
|--------|-------------|
| `addRtpRequest(UUID playerId, Long timestamp)` | Stores a timestamp (e.g. for cooldown logic). |
| `getRtpRequest(UUID playerId)` | Gets last RTP timestamp (or `null`). |
| `removeRtpRequest(UUID playerId)` | Clears the stored timestamp. |
| `hasRtpRequest(UUID playerId)` | Returns true if the player has an active record. |
| `getAllRtpRequests()` | Returns a map of all stored RTP timestamps. |

### 🔹 Utility

| Method | Description |
|--------|-------------|
| `isUsingRedis()` | Returns true if Redis backend is active. |
| `getInstance()` | Access the singleton instance (if exposed that way in implementation). |

---

## 🗂️ Internal Fields (Conceptual)

| Field | Purpose |
|-------|---------|
| `useRedis` | Boolean switch for backend mode. |
| `jedis` | Redis pooled client (or `null` in local mode). |
| `tpaRequestStore` | Structure for sender→target tracking. |
| `homeStore` | Player → (homeName → Location) mapping. |
| `spawnStore` | Holds the single global spawn entry. |
| `rtpRequestStore` | Player → last RTP timestamp. |

> Exact concrete types may vary (e.g. `Map`, custom wrapper, or Redis abstractions).

---

## 💡 Usage Examples

```java
import fr.fuzeblocks.homeplugin.core.cache.CacheManager;

CacheManager cacheManager = CacheManager.getInstance();

// --- Homes ---
cacheManager.addHome(player.getUniqueId(), "base", player.getLocation());
Map<String, Location> homes = cacheManager.getHomes(player.getUniqueId());
cacheManager.removeHome(player.getUniqueId(), "base");

// --- Spawn ---
cacheManager.setSpawn(spawnLocation);
Location spawn = cacheManager.getSpawn();
cacheManager.clearSpawn();

// --- TPA ---
cacheManager.addTpaRequest(playerA.getUniqueId(), playerB.getUniqueId());
boolean exists = cacheManager.hasTpaRequest(playerA.getUniqueId(), playerB.getUniqueId());
cacheManager.removeTpaRequest(playerA.getUniqueId(), playerB.getUniqueId());

// --- RTP ---
cacheManager.addRtpRequest(player.getUniqueId(), System.currentTimeMillis());
boolean hasCooldown = cacheManager.hasRtpRequest(player.getUniqueId());
Long lastUse = cacheManager.getRtpRequest(player.getUniqueId());
cacheManager.removeRtpRequest(player.getUniqueId());
```

---

## ✅ Best Practices

- Always check `canSetHome` through `HomePermissionManager` before calling `addHome`.
- When using Redis in clustered server setups, rely on `loadAllHomesToCache` after player join to warm the local cache.
- Use `clearAllHomes()` only for administrative resets or migrations.
- For RTP cooldown logic, compare `(System.currentTimeMillis() - lastUse)` to your configured delay.

---

## 🛠 Integration Tips

| Scenario | Recommendation |
|----------|---------------|
| High-scale network | Enable Redis for cross-instance sync of homes & TPA. |
| Single server | Local mode is sufficient; reduces external dependencies. |
| Migrating to Redis | Preload data then restart with Redis enabled to avoid partial state. |
| Debugging | Log `isUsingRedis()` at startup to confirm backend selection. |

---

## 🔐 Concurrency & Consistency Notes

- Local maps are fast but not shared across multiple JVM instances.
- Redis mode enables near real-time synchronization—ensure proper TTL or cleanup for transient data (like TPA) if implemented in future updates.
- If you extend functionality (e.g., multi-sender TPA queues), adjust data structures accordingly.

---

## 📎 Related Components

- `HomeYMLManager` / `HomeSQLManager` / `HomeManager` ([`core/.../core/home`](https://github.com/fuzeblocks/HomePlugin/tree/main/core/src/main/java/fr/fuzeblocks/homeplugin/core/home)) — Persistent home storage backends.
- `HomePermissionManager` — Determines whether a player may add more homes.
- `SpawnYMLManager` / `SpawnSQLManager` / `SpawnManager` ([`core/.../core/spawn`](https://github.com/fuzeblocks/HomePlugin/tree/main/core/src/main/java/fr/fuzeblocks/homeplugin/core/spawn)) — Persistent spawn storage backends.
- Event system (`fr.fuzeblocks.homeplugin.core.event`) — Can be used to hook into home/spawn changes (if events are emitted).