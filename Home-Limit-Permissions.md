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
