# 🌀 Warp Managers – `fr.fuzeblocks.homeplugin.warp.*`

HomePlugin now centralizes warp operations behind a unified facade: `WarpManager`.  
It delegates to the active storage backend so your integrations remain storage‑agnostic.

- Preferred entry points:
  - `HomePlugin.getWarpManager()` — plugin-level accessor
  - `WarpManager.getInstance()` — static singleton (if exposed in your current branch)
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

- creating a warp by name
- creating or updating a warp at an explicit `Location`
- renaming a warp
- relocating a warp
- listing warp names
- listing warp locations
- fetching one warp location by name
- checking existence
- deleting a warp
- accessing cache layer (when exposed by manager API)

> Keep your code manager-driven (not backend-driven) so your plugin remains compatible with YAML/SQL setups.

---

## ✅ Usage (Facade, storage‑agnostic)

```java
import fr.fuzeblocks.homeplugin.HomePlugin;
import fr.fuzeblocks.homeplugin.warp.WarpManager;
import org.bukkit.Location;

WarpManager warps = HomePlugin.getWarpManager(); // preferred

// Create/update
warps.setWarp("spawn", spawnLocation);

// Read
boolean exists = warps.exist("spawn");
Location location = warps.getWarpLocation("spawn");

// Rename / move
warps.renameWarp("spawn", "main_spawn");
warps.relocateWarp("main_spawn", otherLocation);

// List
for (String name : warps.getWarpsName()) {
    // ...
}

// Delete
warps.deleteWarp("main_spawn");
```

---

## 📴 Offline Warp Management – `fr.fuzeblocks.homeplugin.warp.offline.OfflineWarp`

`OfflineWarp` is a storage‑agnostic interface for UUID-based integrations and maintenance logic.

Use it when your workflow:

- runs without an online `Player`
- targets users by UUID
- needs offline-safe warp/home-like operations

### 🔗 Offline Warp API (UUID-based)

All methods target a user identified by `UUID` (where relevant in your implementation), while global warp operations remain name-based.

Typical offline capabilities:

- set/create warp data without requiring an online player context
- rename existing entries
- relocate entries to a new `Location`
- list names/locations
- fetch one location by name
- delete entries
- existence checks
- cache access (`getCacheManager()`)
- backend mode checks (e.g., `isYAML()` when exposed)

---

## 🧩 Related Components

- `WarpPermissionManager` — limits/entitlements and access policy
- `CacheManager` — sync/cache layer used by managers
- Warp events — create/update/delete/teleport hooks (if enabled in this branch)
- Teleport/task integration — delayed or controlled teleport workflows

---

## 🧭 Integration Guidance

- Prefer **`WarpManager`** for all in-game and plugin-facing features.
- Prefer **`OfflineWarp`** for UUID-only or maintenance workflows.
- Avoid hard-coding backend assumptions (YAML/SQL) in feature code.
- Keep validation/permission checks in manager/service layer, not command layer only.

---

## 🔁 Migration Notes (older direct-manager usage)

- Move integrations to `HomePlugin.getWarpManager()` (or facade singleton when applicable).
- Replace direct backend calls with facade methods for:
  - create/set
  - rename
  - relocate
  - query/list/delete
- Keep backend-specific logic isolated to migration/admin utilities only.

---

If you want, I can now generate a **strict, signature-accurate version** by adapting this text exactly to your `warps-dev` method names/return types once you paste `WarpManager` + `OfflineWarp` interfaces here.