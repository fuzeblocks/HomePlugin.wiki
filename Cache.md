# 🧠 CacheManager – HomePlugin API

The `CacheManager` class manages the in-memory cache of player homes, spawns, and TPA requests in **HomePlugin**. It optimizes performance by minimizing access to persistent storage (YAML files or Redis).

---

## 🧰 Available Methods

### 🔹 `addTpaRequest(UUID sender, UUID target)`

Adds a TPA request from player `sender` to player `target` in the cache.

---

### 🔹 `getTpaRequest(UUID sender)`

Returns the UUID of the target player for a TPA request sent by `sender`, or `null` if none exists.

---

### 🔹 `hasTpaRequest(UUID sender)`

Checks if a TPA request exists for `sender`.

---

### 🔹 `removeTpaRequest(UUID sender)`

Removes the TPA request of `sender`.

---

### 🔹 `getAllTpaSenders()`

Returns a set of UUIDs for all players who have sent TPA requests in the cache.

---

### 🔹 `addHome(UUID playerId, String homeName, Location location)`

Adds or updates the home `homeName` for the player identified by `playerId` in the cache.

---

### 🔹 `removeHome(UUID playerId, String homeName)`

Removes the home `homeName` for player `playerId` from the cache.

---

### 🔹 `getHomes(UUID playerId)`

Returns a map of home names to their locations for player `playerId`.

---

### 🔹 `clearHomes(UUID playerId)`

Removes all homes for player `playerId` from the cache.

---

### 🔹 `clearAllHomes()`

Removes all homes for all players from the cache and persistent storage (Redis or local).

---

### 🔹 `loadAllHomesToCache(Player player)`

Loads all homes of the player from the main `HomeManager` into the cache.

---

### 🔹 `setSpawn(Location location)`

Sets the global spawn location in the cache.

---

### 🔹 `getSpawn()`

Retrieves the global spawn location from the cache.

---

### 🔹 `clearSpawn()`

Clears the global spawn location from the cache.

---

### 🔹 `isUsingRedis()`

Returns whether Redis is used for storage or local storage.

---

## 🗂️ Internal Fields

* `useRedis`: Boolean indicating if Redis is used.
* `jedis`: Redis client instance (`JedisPooled`), null if using local storage.
* `tpaRequestStore`, `homeStore`, `spawnStore`: Storage abstractions (Redis or local).

---

## 💡 Example Usage

```java
CacheManager cacheManager = CacheManager.getInstance();

// Add a home
cacheManager.addHome(player.getUniqueId(), "myHome", location);

// Retrieve all homes of a player
Map<String, Location> homes = cacheManager.getHomes(player.getUniqueId());

// Remove a home
cacheManager.removeHome(player.getUniqueId(), "myHome");

// Load all player homes into cache
cacheManager.loadAllHomesToCache(player);

// Clear all homes for all players
cacheManager.clearAllHomes();

// Manage spawn
cacheManager.setSpawn(spawnLocation);
Location spawn = cacheManager.getSpawn();
cacheManager.clearSpawn();
```
