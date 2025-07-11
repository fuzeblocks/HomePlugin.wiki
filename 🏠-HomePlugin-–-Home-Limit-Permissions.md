```markdown
# 🏠 HomePlugin – Home Limit Permissions

This page explains how to manage home limits per player or group using permissions in **HomePlugin**.

---

## 🔧 Feature Overview

HomePlugin allows server administrators to control the maximum number of homes each player can set based on permission nodes. This system is compatible with popular permission managers like **LuckPerms**.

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

## 🛠️ Implementation Status

This feature is currently in development and will provide flexible and precise home limit control via permissions.

---

## 📌 Benefits

- Simplifies home limit management per player or group.
- Integrates seamlessly with popular permission plugins.
- Offers granular control for server administrators.

---

## 🔗 Related Discussions & Issues

- [Manage home number per player, with permissions (Issue #7)](https://github.com/fuzeblocks/HomePlugin/issues/7)

---

*Thanks to the community for the suggestion and ongoing feedback!*
```
