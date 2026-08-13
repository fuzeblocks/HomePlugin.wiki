# 🧩 HomePlugin – API Documentation
Welcome to the API documentation for HomePlugin, developed by fuzeblocks.  
This guide is for developers integrating the plugin in addons, interop with other plugins, or automation tools.

---

## 🏗️ Project Structure

HomePlugin is now split into three Maven modules:

- **`core`** — shared logic and public API (managers, events, storage backends, main plugin class). This is the module addon developers should depend on.
- **`profiles/legacy`** — Spigot 1.20.4 GUI implementation, shaded with `core` into the deployable plugin jar.
- **`profiles/modern`** — Paper (latest) GUI implementation, shaded with `core` into the deployable plugin jar.

Only `legacy-*.jar` or `modern-*.jar` (depending on your server platform) should be dropped into your `plugins/` folder — these are the complete, deployable plugin jars with `core` bundled in. The `core` module itself is not meant to run standalone; addon developers depend on it at compile time (`provided`/`compileOnly` scope) since it will already be present at runtime via whichever platform jar is installed.

---

## 📦 Core Packages

All shared logic, including the main plugin class, now lives in the `core` module under `fr.fuzeblocks.homeplugin.*`.

- `fr.fuzeblocks.homeplugin.HomePlugin`
  - The main plugin class (`core/src/main/java/fr/fuzeblocks/homeplugin/HomePlugin.java`), shared by both `legacy` and `modern` builds.
- `fr.fuzeblocks.homeplugin.core.event`
  - Bukkit events you can listen to (homes, spawn, RTP, teleport tasks, TPA).
  - All events share a base that exposes `getType()` for the active storage backend.
- `fr.fuzeblocks.homeplugin.core.home` / `fr.fuzeblocks.homeplugin.core.spawn`
  - Unified managers (`HomeManager`, `SpawnManager`) that delegate to YAML or SQL backends.
- `fr.fuzeblocks.homeplugin.core.language`
  - `LanguageManager`, merge/update tooling, and the `/lang` command surface.
- `fr.fuzeblocks.homeplugin.core.sync`
  - `SyncMethod` enum (`MYSQL`, `YAML`) indicating the active storage/sync mode.
- `fr.fuzeblocks.homeplugin.core.cache`
  - `CacheManager` (Redis, Map) class to manage the cache.
- `fr.fuzeblocks.homeplugin.core.task`
  - Unified managers that manage every request made when a teleportation is needed.
- `fr.fuzeblocks.homeplugin.core.rtp`
  - Unified request store to save RTP requests in the cache.
- `fr.fuzeblocks.homeplugin.core.warps`
  - `WarpManager`, `WarpData`, and related SQL/YAML/input handling for warps.
- `fr.fuzeblocks.homeplugin.core.economy`
  - `EconomyManager`, the Vault-backed economy bridge.
- `fr.fuzeblocks.homeplugin.core.audience`
  - `AudienceProvider` interface — platform-specific implementations (`SpigotAudienceProvider`, `PaperAudienceProvider`) live in the `legacy`/`modern` modules respectively.
- `fr.fuzeblocks.homeplugin.gui`
  - `GuiBridge` / `GuiBridgeFactory` / `GUIManager` — the platform-agnostic GUI contract, implemented separately in `legacy` (`gui.legacy.LegacyGuiBridge`) and `modern` (`gui.modern.ModernGuiBridge`).

---

## 🔁 Detecting the Active Backend

You can retrieve the active storage/sync backend (YAML or MYSQL) in two ways:

- From any HomePlugin event:
  - `SyncMethod getType()`
- Globally from the plugin:
  - `SyncMethod fr.fuzeblocks.homeplugin.HomePlugin.getRegistrationType()`

Possible values:
- `MYSQL` — MySQL database is used for persistence/sync.
- `YAML` — Local YAML files are used.

Use this to adapt your logic (for example, async DB operations vs lightweight file access).

Example:
```java
import fr.fuzeblocks.homeplugin.HomePlugin;
import fr.fuzeblocks.homeplugin.core.sync.SyncMethod;

SyncMethod active = HomePlugin.getRegistrationType();
if (active == SyncMethod.MYSQL) {
    // Use DB-friendly strategies
}
```

---

## 🔗 Quick Links

- Events reference: see [Events](https://github.com/fuzeblocks/HomePlugin/tree/main/core/src/main/java/fr/fuzeblocks/homeplugin/core/event)
- Main plugin class: see [HomePlugin.java](https://github.com/fuzeblocks/HomePlugin/blob/main/core/src/main/java/fr/fuzeblocks/homeplugin/HomePlugin.java)
- Home managers (facade + YAML/SQL): see [Home Managers](https://github.com/fuzeblocks/HomePlugin/blob/main/core/src/main/java/fr/fuzeblocks/homeplugin/core/home/HomeManager.java)
- Spawn managers (facade + YAML/SQL): see [Spawn Managers](https://github.com/fuzeblocks/HomePlugin/blob/main/core/src/main/java/fr/fuzeblocks/homeplugin/core/spawn/SpawnManager.java)
- Warp managers (facade + YAML/SQL): see [Warp Managers](https://github.com/fuzeblocks/HomePlugin/blob/main/core/src/main/java/fr/fuzeblocks/homeplugin/core/warps/WarpManager.java)
- Language management and `/lang` command: see [Language Management](https://github.com/fuzeblocks/HomePlugin/blob/main/core/src/main/java/fr/fuzeblocks/homeplugin/core/language/LanguageManager.java)
- GUI contract (platform-agnostic): see [GuiBridge](https://github.com/fuzeblocks/HomePlugin/blob/main/core/src/main/java/fr/fuzeblocks/homeplugin/gui/GuiBridge.java)
- Legacy GUI implementation (Spigot 1.20.4): see [LegacyGuiBridge](https://github.com/fuzeblocks/HomePlugin/blob/main/profiles/legacy/src/main/java/fr/fuzeblocks/homeplugin/gui/legacy/LegacyGuiBridge.java)
- Modern GUI implementation (Paper): see [ModernGuiBridge](https://github.com/fuzeblocks/HomePlugin/blob/main/profiles/modern/src/main/java/fr/fuzeblocks/homeplugin/gui/modern/ModernGuiBridge.java)
- JavaDoc (latest): [see](https://fuzeblocks.github.io/HomePlugin/)

---

## 📌 Version Badge

[![](https://jitpack.io/v/fuzeblocks/HomePlugin.svg)](https://jitpack.io/#fuzeblocks/HomePlugin)

---

## 🛠️ Maven (via JitPack)

HomePlugin is a multi-module Maven project, so to depend on the shared API for addon development, add the JitPack repository and target the **`core`** module specifically:

```xml
<repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
</repository>

<dependency>
    <groupId>com.github.fuzeblocks.HomePlugin</groupId>
    <artifactId>core</artifactId>
    <version>Tag</version> <!-- Replace Tag with a release/tag, a short commit hash, or 'main-SNAPSHOT' -->
    <scope>provided</scope>
</dependency>
```

> Use `provided` scope: `core`'s classes are already bundled into whichever platform jar (`legacy` or `modern`) is running on the server, so your addon shouldn't repackage them.

---

## 🛠️ Gradle

Groovy DSL (`settings.gradle`):
```groovy
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        mavenCentral()
        maven { url 'https://jitpack.io' }
    }
}
```

`build.gradle`:
```groovy
dependencies {
    compileOnly 'com.github.fuzeblocks.HomePlugin:core:Tag' // Replace Tag with a release/tag
}
```

Kotlin DSL (`settings.gradle.kts`):
```kotlin
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        mavenCentral()
        maven("https://jitpack.io")
    }
}
```

`build.gradle.kts`:
```kotlin
dependencies {
    compileOnly("com.github.fuzeblocks.HomePlugin:core:Tag")
}
```

---

## 📥 Installing the Plugin (server admins)

Addon developers depend on `core`, but server admins should instead download the ready-to-use plugin jar from [Releases](https://github.com/fuzeblocks/HomePlugin/releases):

- **Spigot / Paper 1.20.4** → `legacy-<version>.jar`
- **Paper (latest, 1.21+)** → `modern-<version>.jar`

Drop the appropriate jar into your `plugins/` folder — no other jars are needed, both bundle `core` and all required dependencies via shading.

---

## ▶️ What to Read Next

- Storage managers and limits:
  - `HomeManager` (delegates to `HomeYMLManager`/`HomeSQLManager`)
  - `HomePermissionManager` (permission-based limits)
- `SpawnManager` for per-world spawns
- Event hooks to observe or alter Home/Spawn/TP flows