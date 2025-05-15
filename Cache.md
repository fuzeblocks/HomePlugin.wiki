# 🧠 CacheManager – HomePlugin API

The `CacheManager` class is responsible for managing the in-memory cache of player homes in the **HomePlugin**. It boosts performance by minimizing access to persistent storage (YAML or MySQL).

---

## 🧰 Available Methods

### 🔹 `addHomeInCache(Player player, String homeName, Location location)`
Adds a home to the cache for the specified player.

---

### 🔹 `getHomesInCache(Player player)`
Returns a `HashMap<String, Location>` containing all cached homes for the specified player.

---

### 🔹 `delHomeInCache(Player player, String homeName)`
Removes a specific home from the cache for the given player.

---

### 🔹 `clear()`
Completely clears the cache for all players.

---

### 🔹 `clearPlayer(Player player)`
Clears the cache only for the specified player.

---

### 🔹 `addAllPlayerHomes(Player player)`
Loads all homes of the specified player from the persistent storage into the cache.

---

## 🗂️ Internal Fields

### 🗃️ `playerHomes`
A `HashMap<UUID, HashMap<String, Location>>` that stores all cached homes, organized per player.

---

## 💡 Example Usage

```java
CacheManager cacheManager = CacheManager.getInstance();

// Get a player (example)
Player player = Bukkit.getPlayer("examplePlayer");

// Add a new home at a specific location
Location homeLocation = new Location(world, x, y, z);
cacheManager.addHomeInCache(player, "home1", homeLocation);

// Retrieve all cached homes for the player
HashMap<String, Location> homes = cacheManager.getHomesInCache(player);

// Remove a specific home from cache
cacheManager.delHomeInCache(player, "home1");

// Clear the entire cache
cacheManager.clear();

// Clear cache for a specific player
cacheManager.clearPlayer(player);

// Load all player homes into the cache
cacheManager.addAllPlayerHomes(player);
