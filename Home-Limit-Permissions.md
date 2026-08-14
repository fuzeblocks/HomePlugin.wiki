This page explains how to manage home limits per player or group using permissions in **HomePlugin**.

---

## 🎯 Permission Node Structure

The permission nodes follow this pattern:

```

homeplugin.limit.<number> //Maximum 100

```

Where `<number>` is the maximum amount of homes a player or group can have.

---

## ⚙️ Examples

| Permission Node         | Max Homes Allowed |
|------------------------|-------------------|
| `homeplugin.limit.1`    | 1                 |
| `homeplugin.limit.5`    | 5                 |
| `homeplugin.limit.10`   | 10                |

Maximum : 100

---

## 📝 Behavior

- The plugin checks permissions from highest to lowest limit.
- If a player has multiple limit permissions, the highest applicable limit is used.
- If no matching permission is found, the plugin falls back to a default home limit.

---

## 🧩 HomePermissionManager API

The `HomePermissionManager` centralizes the logic used by the plugin to determine how many homes a player may set and whether they are allowed to create another one.

### Package
`fr.fuzeblocks.homeplugin.core.home`

### Class
`public class HomePermissionManager`

This is a static utility class (no instantiation required).

### Default Limit Source
The default maximum number of homes (when no `homeplugin.limit.<n>` permission is present) is loaded from:
```
Config.Home.DefaultHomeLimit
```
inside the plugin configuration (`config.yml`).  
It is cached in the constant:
```java
private static final int DEFAULT_LIMIT = HomePlugin.getConfigurationSection().getInt("Config.Home.DefaultHomeLimit");
```

### Permission Evaluation Logic

`getMaxHomes(player)` iterates from `1` to `100` and checks for each permission node:
```
homeplugin.limit.<i>
```
Every time the player has a node, the current maximum is updated to that number.  
Result: the HIGHEST limit (up to 100) that the player possesses is returned.  
If the player has none of the nodes, the configured default value is used.

> Note: Even if the description earlier says "checks from highest to lowest", the implementation loops upward (1 → 100). The result is effectively the same: the final stored value is the highest permission the player owns.

### Methods

#### `public static int getMaxHomes(Player player)`
- Determines the maximum number of homes a player can have.
- Checks all permission nodes `homeplugin.limit.1` through `homeplugin.limit.100`.
- Returns:
  - Highest matching numeric permission found.
  - Or the configured default limit if none are present.

#### `public static boolean canSetHome(Player player)`
- Returns `true` if the player is still below their maximum home quota.
- Internally compares:
  ```
  HomePlugin.getHomeManager().getHomeNumber(player) < getMaxHomes(player)
  ```

### Example Usage

```java
import fr.fuzeblocks.homeplugin.core.home.HomePermissionManager;
import org.bukkit.entity.Player;

public void tryCreateHome(Player player, String homeName) {
    if (HomePermissionManager.canSetHome(player)) {
        boolean created = HomePlugin.getHomeManager().addHome(player, homeName);
        if (created) {
            player.sendMessage("Home '" + homeName + "' has been set! (" +
                    HomePlugin.getHomeManager().getHomeNumber(player) + "/" +
                    HomePermissionManager.getMaxHomes(player) + ")");
        } else {
            player.sendMessage("A home with that name already exists.");
        }
    } else {
        player.sendMessage("You have reached your home limit (" +
                HomePermissionManager.getMaxHomes(player) + ").");
    }
}
```

### Practical Permission Setup Examples

- Give default players a limit of 3 via config (`Config.Home.DefaultHomeLimit: 3`), and no explicit permission nodes.
- Assign VIPs:
  ```
  - homeplugin.limit.10
  ```
- Assign Elite:
  ```
  - homeplugin.limit.25
  ```
- Assign Staff unlimited-like (choose an upper bound you keep enabled, e.g. 100):
  ```
  - homeplugin.limit.100
  ```

### Edge & Implementation Notes

- Maximum checked is hard-coded to 100; permissions above `homeplugin.limit.100` are ignored.
- If you raise the theoretical cap, you must also update the loop in `getMaxHomes`.
- Performance impact is negligible (100 simple permission checks).
- Ensure the default limit in the config is not higher than the maximum looped value unless you also expand the code.
- Avoid granting multiple large overlapping nodes unnecessarily; while safe, it is cleaner to give only the highest intended node.

### Troubleshooting

| Symptom | Cause | Resolution |
|---------|-------|-----------|
| Player stuck at low limit | Missing higher permission | Verify group inheritance / luckperms assignment |
| Player sees limit 0 | Misconfigured `Config.Home.DefaultHomeLimit` (e.g. 0) | Set to a positive integer |
| Player cannot add home though under limit | Home name collision | Check `addHome` return value / name uniqueness |
| Limit not updating after changing permissions | Cached by your permissions plugin | Run a permission cache refresh / re-log player |

### Summary

Use permission nodes `homeplugin.limit.<n>` (1–100) to tailor per-group limits.  
`HomePermissionManager` resolves the effective maximum and `canSetHome` enforces it seamlessly before adding new homes.

---