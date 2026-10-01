# 🏠 Home Managers – `fr.fuzeblocks.homeplugin.core.home.*`

HomePlugin now centralizes home operations behind a single facade: `HomeManager`. It delegates to the active storage backend (YAML or SQL) so your code can stay storage‑agnostic.

- Preferred entry points:
  - `HomePlugin.getHomeManager()` — plugin-level accessor
  - `HomeManager.getInstance()` — static singleton
- Backends are selected by plugin configuration. You can still interact with concrete managers when you need backend-specific control.

> `HomeManager` and its backends live in the shared `core` module. This package is identical whether the server is running the `legacy` (Spigot 1.20.4) or `modern` (Paper) build.

Related Javadoc:
- [HomeManager](https://fuzeblocks.github.io/HomePlugin/apidocs/fr/fuzeblocks/homeplugin/core/home/HomeManager.html)
- [HomeYMLManager](https://fuzeblocks.github.io/HomePlugin/apidocs/fr/fuzeblocks/homeplugin/core/home/yml/HomeYMLManager.html)
- [HomeSQLManager](https://fuzeblocks.github.io/HomePlugin/apidocs/fr/fuzeblocks/homeplugin/core/home/sql/HomeSQLManager.html)
- [HomePlugin.getHomeManager()](https://fuzeblocks.github.io/HomePlugin/apidocs/fr/fuzeblocks/homeplugin/HomePlugin.html#getHomeManager())

---

## 📦 Supported Backends

| Backend | Manager Class | Package | Typical Use |
|---------|---------------|---------|-------------|
| YAML (local file) | `HomeYMLManager` | `fr.fuzeblocks.homeplugin.core.home.yml` | Simple / single‑server |
| MySQL (database) | `HomeSQLManager` | `fr.fuzeblocks.homeplugin.core.home.sql` | Networks / multi‑instance |

Tip: Use the facade (`HomeManager`) for most integrations. Reach for concrete managers only if you must control files, connections, or migrations.

---

## 🔗 Unified Home API (via `HomeManager`)

Each method forwards to the active backend (YAML or SQL) with identical behavior.

- `boolean addHome(Player player, String name)`  
  Create a home at the player's current location. Returns false if the name already exists.

- `boolean setHome(Player player, String name, Location location)`  
  Create or overwrite a home at an explicit location.

- `boolean renameHome(Player player, String oldHomeName, String newHomeName)`  
  Rename an existing home.

- `boolean relocateHome(Player player, String homeName, Location newLocation)`  
  Move an existing home to a new location.

- `List<Location> getHomesLocation(Player player)`  
  All home locations for the player.

- `int getHomeNumber(Player player)`  
  Count of a player's homes.

- `List<String> getHomesName(Player player)`  
  All home names for the player.

- `Location getHomeLocation(Player player, String homeName)`  
  Location for a specific home, or `null` if missing.

- `boolean deleteHome(Player player, String homeName)`  
  Remove the named home.

- `boolean exist(Player player, String homeName)`  
  Check if the named home exists.

- `boolean isStatus(Player player)`  
  Status flag (plugin‑specific; see Status/limits logic).

- `CacheManager getCacheManager()`  
  Access the cache layer used by the active backend.

---

## ✅ Usage (Facade, storage‑agnostic)

```java
import fr.fuzeblocks.homeplugin.HomePlugin;
import fr.fuzeblocks.homeplugin.core.home.HomeManager;
import org.bukkit.Location;
import org.bukkit.entity.Player;

HomeManager homes = HomePlugin.getHomeManager(); // or HomeManager.getInstance()

// Create at player's current location
boolean created = homes.addHome(player, "spawn");

// Create at an explicit location
Location base = new Location(world, 100.5, 64, -32.5, 90f, 0f);
boolean set = homes.setHome(player, "base", base);

// Rename and relocate
homes.renameHome(player, "base", "main");
homes.relocateHome(player, "main", base.add(10, 0, 0));

// Query
int count = homes.getHomeNumber(player);
boolean exists = homes.exist(player, "main");
Location where = homes.getHomeLocation(player, "main");
for (String name : homes.getHomesName(player)) {
    // ...
}

// Delete
homes.deleteHome(player, "spawn");
```

---

## 🧰 Concrete Managers (advanced)

- YAML
  - Class: `HomeYMLManager`
  - Package: `fr.fuzeblocks.homeplugin.core.home.yml`
  - Constructor: `HomeYMLManager(File file)`
  - Stores to a local YAML via `YamlConfiguration`.
  - Javadoc: [HomeYMLManager](https://fuzeblocks.github.io/HomePlugin/apidocs/fr/fuzeblocks/homeplugin/core/home/yml/HomeYMLManager.html)

- MySQL
  - Class: `HomeSQLManager`
  - Package: `fr.fuzeblocks.homeplugin.core.home.sql`
  - Constructor: `HomeSQLManager()`
  - Persists to a SQL database; suited for multi‑server setups.
  - Javadoc: [HomeSQLManager](https://fuzeblocks.github.io/HomePlugin/apidocs/fr/fuzeblocks/homeplugin/core/home/sql/HomeSQLManager.html)

Use `HomePlugin.getHomeManager()` unless you specifically need to operate the YAML file directly or manage SQL concerns.

---

## 🧩 Related Components

- `HomePermissionManager` (`fr.fuzeblocks.homeplugin.core.home`) — Check limits/entitlements before creation.
- `CacheManager` (`fr.fuzeblocks.homeplugin.core.cache`) — In‑memory / Redis sync layer used by managers.
- Events (`fr.fuzeblocks.homeplugin.core.event`) — Hook into lifecycle (e.g., created/teleport). See Events doc.
- `TaskManager.homeTask(...)` (`fr.fuzeblocks.homeplugin.core.task`) — Integrates with delayed teleports.

---

## 🔁 Migration Notes (from older direct-manager usage)

- Prefer `HomePlugin.getHomeManager()` or `HomeManager.getInstance()` to remain backend‑agnostic.
- New/expanded API in the facade:
  - `setHome(...)` for explicit coordinates
  - `renameHome(...)`
  - `relocateHome(...)`
- `addHome(...)` continues to create at the player's current location, preserving previous behavior.
- `isStatus(...)` remains implementation‑specific; consult your status/limits policy before gating actions.

---

Need YAML→MySQL migration helpers or examples using `CacheManager` and events? Ask and we'll include a dedicated section.

---

## 📴 Offline Home Management – `fr.fuzeblocks.homeplugin.core.home.offline.OfflineHome`

`OfflineHome` is a storage‑agnostic interface for managing homes by **UUID** instead of `Player`.  
It's meant for integrations and maintenance code that:

- run without an online `Player` object
- operate on users identified only by UUID
- need the same semantics as `HomeManager`, but offline

Source: [`OfflineHome`](https://github.com/fuzeblocks/HomePlugin/blob/main/core/src/main/java/fr/fuzeblocks/homeplugin/core/home/offline/OfflineHome.java)

### 🔗 Offline Home API (UUID‑based)

All methods target a single player identified by `UUID`:

- `boolean setHome(UUID uuid, String name, Location location)`  
  Create or overwrite a home at the given location for the specified UUID.

- `boolean renameHome(UUID uuid, String oldHomeName, String newHomeName)`  
  Rename an existing home for that UUID.

- `boolean relocateHome(UUID uuid, String homeName, Location newLocation)`  
  Move an existing home to a new location.

- `List<Location> getHomesLocation(UUID uuid)`  
  All home locations for the UUID.

- `int getHomeNumber(UUID uuid)`  
  Number of homes registered for the UUID.

- `List<String> getHomesName(UUID uuid)`  
  All home names for the UUID.

- `Location getHomeLocation(UUID uuid, String homeName)`  
  Location of the given home, or `null` if it doesn't exist.

- `boolean deleteHome(UUID uuid, String homeName)`  
  Delete the named home for the UUID.

- `boolean exist(UUID uuid, String homeName)`  
  Check if the given home exists for the UUID.

- `CacheManager getCacheManager()`  
  Cache layer used by the underlying offline implementation.

- `default boolean isYAML()`  
  Returns `true` when the active registration/storage type is YAML  
  (internally checks `HomePlugin.getRegistrationType().equals(SyncMethod.YAML)`).

### 🧭 When to use `OfflineHome` vs `HomeManager`

- Use **`HomeManager`** when:
  - you already have a `Player`
  - you're writing typical in‑game commands or features

- Use **`OfflineHome`** when:
  - you only have a `UUID` (e.g., from a database, import, or external system)
  - you're writing tools or services that must not depend on the player being online

---