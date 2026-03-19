# 🌀 Warp Managers – `fr.fuzeblocks.homeplugin.warps.*`

HomePlugin now centralizes warp operations behind a unified facade: `WarpManager`.  
It delegates to the active storage backend so your integrations remain storage‑agnostic.

- Preferred entry points:
  - `HomePlugin.getWarpManager()` — plugin-level accessor
  - `WarpManager.getInstance()` — static singleton
- Backends are selected by plugin configuration.
- Use concrete implementations only when you need backend-specific behavior.

---

## 📦 Supported Backends

| Backend | Typical Use |
|---------|-------------|
| YAML (local file) | Simple / single-server |
| SQL (database) | Networks / multi-instance |

Tip: For most integrations, use the facade (`WarpManager`) only.

---

## 🔗 Unified Warp API (via `WarpManager`)

`WarpManager` is the recommended integration surface for warp lifecycle operations.

Typical capabilities include:

- creating a warp (via `WarpData` object)
- renaming a warp
- relocating a warp
- listing warp names (`Set<String>`)
- fetching full warp data by name (`WarpData`)
- checking existence
- deleting a warp
- accessing cache layer (`getCacheManager()`)

> Keep your code manager-driven (not backend-driven) so your plugin remains compatible with YAML/SQL setups.

---

## ✅ Usage (Facade, storage‑agnostic)

```java
import fr.fuzeblocks.homeplugin.HomePlugin;
import fr.fuzeblocks.homeplugin.warps.WarpData;
import fr.fuzeblocks.homeplugin.warps.WarpManager;
import org.bukkit.Location;

WarpManager warps = HomePlugin.getWarpManager(); // preferred

// Create/update — wrap your data in a WarpData first
WarpData newWarp = new WarpData("spawn", player.getName(), player.getUniqueId(), spawnLocation);
warps.addWarp(newWarp);

// Read
boolean exists = warps.warpExists("spawn");
Location location = warps.getWarp("spawn").getLocation();

// Rename / move
warps.renameWarp("spawn", "main_spawn");
warps.relocateWarp("main_spawn", otherLocation);

// List
for (String name : warps.getWarpNames()) {
    // ...
}

// Delete
warps.deleteWarp("main_spawn");
```

📴 Offline Warp Management

    ⚠️ Not available in warps-dev.
    There is no OfflineWarp class for warps in this branch.
    Offline/UUID-based management is currently available only for homes via fr.fuzeblocks.homeplugin.home.offline.OfflineHome.

🧩 Related Components

    WarpData — immutable data model for a single warp entry (fr.fuzeblocks.homeplugin.warps.WarpData)
    Warp interface — the contract implemented by WarpManager, WarpYMLManager, and WarpSQLManager
    CacheManager — sync/cache layer accessed via WarpManager.getCacheManager()
    OnWarpTeleportEvent — teleport hook (fr.fuzeblocks.homeplugin.event)
    WarpGUIManager — GUI management layer for warp UIs

🧭 Integration Guidance

    Prefer WarpManager for all in-game and plugin-facing features.
    Avoid hard-coding backend assumptions (YAML/SQL) in feature code.
    Keep validation/permission checks in manager/service layer, not command layer only.

🔁 Migration Notes (older direct-manager usage)

    Move integrations to HomePlugin.getWarpManager() (or WarpManager.getInstance()).
    Replace direct backend calls with facade methods for:
        create/set → addWarp(new WarpData(name, creatorName, uuid, location))
        rename → renameWarp(oldName, newName)
        relocate → relocateWarp(name, newLocation)
        query/list → warpExists(name), getWarp(name), getWarpNames(), getAllWarps()
        delete → deleteWarp(name)
    Keep backend-specific logic isolated to migration/admin utilities only.
