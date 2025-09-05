# 🏠 Home Managers – `fr.fuzeblocks.homeplugin.home.*`

The HomePlugin API provides functionality to manage player homes on a Minecraft server.  
Two storage backends are supported:

| Backend | Manager Class | Package | Use Case |
|---------|---------------|---------|----------|
| YAML (local file) | `HomeYMLManager` | `fr.fuzeblocks.homeplugin.home.yml` | Simple / single-server setups |
| MySQL (database) | `HomeSQLManager` | `fr.fuzeblocks.homeplugin.home.sql` | Networks / multi-instance / persistence |

The plugin internally selects the active manager, but you can also directly interact with either implementation when needed.

---

## 📦 YAML HomeManager

Use when storing homes in a local YAML file.

### Class
`HomeYMLManager`

### Constructor
```java
public HomeYMLManager(File file)
```

### Methods

- `boolean addHome(Player player, String name)`  
  Adds a home for the player.  
  Returns: `true` if created, `false` if a home with that name already exists.

- `List<Location> getHomesLocation(Player player)`  
  Returns all home locations of the player.

- `int getHomeNumber(Player player)`  
  Returns the number of homes the player has.

- `List<String> getHomesName(Player player)`  
  Returns all home names of the player.

- `CacheManager getCacheManager()`  
  Returns the cache manager instance.

- `Location getHomeLocation(Player player, String homeName)`  
  Returns the location of a specific home, or `null` if it does not exist.

- `boolean deleteHome(Player player, String homeName)`  
  Deletes the specified home.  
  Returns: `true` if removed, `false` otherwise.

- `boolean isStatus(Player player)`  
  Returns a status value (implementation-specific).

- `boolean exist(Player player, String homeName)`  
  Checks if the named home exists for the player.

### YAML Usage Example
```java
File file = new File("plugins/HomePlugin/homes.yml");
HomeYMLManager homeManager = new HomeYMLManager(file); // Or HomePlugin.getHomeYMLManager();

// Add a home
boolean success = homeManager.addHome(player, "homeName");

// Get locations
List<Location> locations = homeManager.getHomesLocation(player);

// Count homes
int numberOfHomes = homeManager.getHomeNumber(player);

// List names
List<String> homeNames = homeManager.getHomesName(player);

// Delete a home
boolean deleted = homeManager.deleteHome(player, "homeName");

// Check existence
boolean exists = homeManager.exist(player, "homeName");
```

---

## 🗄️ MySQL HomeManager

Use when storing homes in a MySQL database (recommended for multi-server environments).

### Class
`HomeSQLManager`

### Methods

- `boolean addHome(Player player, String name)`  
  Adds a home for the player.  
  Returns: `true` if successful, `false` otherwise.

- `List<Location> getHomesLocation(Player player)`  
  Returns all home locations of the player.

- `int getHomeNumber(Player player)`  
  Returns the number of homes the player has.

- `List<String> getHomesName(Player player)`  
  Returns the list of home names.

- `CacheManager getCacheManager()`  
  Returns the cache manager instance.

- `Location getHomeLocation(Player player, String homeName)`  
  Returns the location of a specific home, or `null`.

- `boolean deleteHome(Player player, String homeName)`  
  Deletes the specified home.  
  Returns: `true` if removed, `false` otherwise.

- `boolean isStatus(Player player)`  
  Returns a status value (implementation-specific).

- `boolean exist(Player player, String homeName)`  
  Checks whether the home exists.

### MySQL Usage Example
```java
HomeSQLManager homeManager = HomePlugin.getHomeSQLManager();

// Add a home
boolean success = homeManager.addHome(player, "homeName");

// Get locations
List<Location> locations = homeManager.getHomesLocation(player);

// Count homes
int numberOfHomes = homeManager.getHomeNumber(player);

// List names
List<String> homeNames = homeManager.getHomesName(player);

// Delete a home
boolean deleted = homeManager.deleteHome(player, "homeName");

// Exists?
boolean exists = homeManager.exist(player, "homeName");
```

---

## 🔁 Common Behavior

Both managers expose the same operational surface, allowing you to switch storage backends without changing integration code.  
Use `HomePlugin.getHomeManager()` when you want to stay storage-agnostic.

---

## 🧩 Related Components

- `HomePermissionManager` — Determines if a player can set more homes.
- `CacheManager` — In-memory / Redis synchronization layer for homes.
- Events (`fr.fuzeblocks.homeplugin.api.event`) — For reacting to changes (if exposed).

---

## ✅ Tips

- Always check limits via `HomePermissionManager.canSetHome(player)` before calling `addHome`.
- Use meaningful, lowercase home names to avoid conflicts.
- To migrate from YAML to MySQL, load homes using YAML manager and reinsert via SQL manager.

---

Let me know if you’d like a merged abstraction section or code samples for migration scripts.