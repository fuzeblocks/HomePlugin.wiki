# 🧠 CacheManager – HomePlugin API

The `CacheManager` class centralizes the in-memory cache and persistent storage (Redis or local) for:
- 🏠 Homes  
- 📍 Spawn  
- 🔄 TPA requests  
- 🎲 RTP requests (new in 0.8)  

It abstracts the backend so the plugin can transparently use **Redis** or **local storage** depending on the configuration.

---

## 🧰 Available Methods

### 🔹 TPA Requests

- `addTpaRequest(UUID sender, UUID target)`  
  Adds a TPA request from `sender` to `target`.

- `hasTpaRequest(UUID sender, UUID target)`  
  Checks if a TPA request exists from `sender` to `target`.

- `removeTpaRequest(UUID sender, UUID target)`  
  Removes the TPA request of `sender` to `target`.

- `getTargetWithSender(UUID sender)`  
  Returns the target UUID for the given sender, or `null` if none.

- `hasIncomingTpa(UUID target)`  
  Checks if a player `target` has incoming TPA requests.

- `getSenderForTarget(UUID target)`  
  Returns the sender UUID for a given target.

- `getTpaTarget(UUID senderId)`  
  Returns the target UUID for a given sender.

- `getAllTpaSenders()`  
  Returns all UUIDs of players who sent TPA requests.

---

### 🔹 Homes

- `addHome(UUID playerId, String homeName, Location location)`  
  Adds or updates a home for the player.

- `removeHome(UUID playerId, String homeName)`  
  Removes a home from the player.

- `getHomes(UUID playerId)`  
  Returns all homes of the player as a map (`homeName → Location`).

- `clearHomes(UUID playerId)`  
  Removes all homes of a player.

- `clearAllHomes()`  
  Removes all homes for all players.

- `loadAllHomesToCache(Player player)`  
  Loads all homes from the `HomeManager` into the cache for the given player.

---

### 🔹 Spawn

- `setSpawn(Location location)`  
  Sets the global spawn location.

- `getSpawn()`  
  Retrieves the global spawn location.

- `clearSpawn()`  
  Clears the global spawn location.

---

### 🔹 RTP (Random Teleportation)

- `addRtpRequest(UUID playerId, Long timestamp)`  
  Registers an RTP request with its timestamp (used for cooldowns).

- `getRtpRequest(UUID playerId)`  
  Retrieves the timestamp of the last RTP request for a player.

- `removeRtpRequest(UUID playerId)`  
  Removes an RTP request for a player.

- `hasRtpRequest(UUID playerId)`  
  Checks if a player has an active RTP request.

- `getAllRtpRequests()`  
  Returns all RTP requests as a map (`UUID → timestamp`).

---

### 🔹 Utility

- `isUsingRedis()`  
  Returns whether Redis is enabled as the backend.

---

## 🗂️ Internal Fields

- `useRedis`: Whether Redis is used.  
- `jedis`: Redis client (`JedisPooled`) or `null` if local.  
- `tpaRequestStore`: Stores TPA requests (Redis/local).  
- `homeStore`: Stores player homes (Redis/local).  
- `spawnStore`: Stores spawn (Redis/local).  
- `rtpRequestStore`: Stores RTP requests (Redis/local).  

---

## 💡 Example Usage

```java
CacheManager cacheManager = CacheManager.getInstance();

// --- Homes ---
cacheManager.addHome(player.getUniqueId(), "base", location);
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
long lastUse = cacheManager.getRtpRequest(player.getUniqueId());
cacheManager.removeRtpRequest(player.getUniqueId());
```