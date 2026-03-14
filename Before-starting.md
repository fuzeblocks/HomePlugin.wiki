# 🧩 HomePlugin – API Documentation

Welcome to the API documentation for HomePlugin, developed by fuzeblocks.  
This guide is for developers integrating the plugin in addons, interop with other plugins, or automation tools.

---

## 📦 Core Packages

- fr.fuzeblocks.homeplugin.event
  - Bukkit events you can listen to (homes, spawn, RTP, teleport tasks, TPA).
  - All events share a base that exposes getType() for the active storage backend.

- fr.fuzeblocks.homeplugin.home / fr.fuzeblocks.homeplugin.spawn
  - Unified managers (HomeManager, SpawnManager) that delegate to YAML or SQL backends.

- fr.fuzeblocks.homeplugin.language
  - LanguageManager, merge/update tooling, and the /lang command surface.

- fr.fuzeblocks.homeplugin.sync
  - SyncMethod enum (MYSQL, YAML) indicating the active storage/sync mode.

- fr.fuzeblocks.homeplugin.cache
  - Cache Manager (Redis, Map) class to manage the cache

- fr.fuzeblocks.homeplugin.task
  - Unified managers that manage every request did when a teleportation is needed
- fr.fuzeblocks.homeplugin.rtp
  - Unified Request Store to save rtp request in the cache

---

## 🔁 Detecting the Active Backend

You can retrieve the active storage/sync backend (YAML or MYSQL) in two ways:

- From any HomePlugin event:
  - SyncMethod getType()

- Globally from the plugin:
  - SyncMethod fr.fuzeblocks.homeplugin.HomePlugin.getRegistrationType()

Possible values:
- MYSQL — MySQL database is used for persistence/sync.
- YAML — Local YAML files are used.

Use this to adapt your logic (for example, async DB operations vs lightweight file access).

Example:
```java
import fr.fuzeblocks.homeplugin.HomePlugin;
import fr.fuzeblocks.homeplugin.sync.SyncMethod;

SyncMethod active = HomePlugin.getRegistrationType();
if (active == SyncMethod.MYSQL) {
    // Use DB-friendly strategies
}
```

---

## 🔗 Quick Links

- Events reference: see [Events](https://github.com/fuzeblocks/HomePlugin/tree/main/src/main/java/fr/fuzeblocks/homeplugin/event)
- Home managers (facade + YAML/SQL): see [Home Managers](https://github.com/fuzeblocks/HomePlugin/blob/main/src/main/java/fr/fuzeblocks/homeplugin/home/HomeManager.java)
- Spawn managers (facade + YAML/SQL): see [Spawn Managers](https://github.com/fuzeblocks/HomePlugin/blob/main/src/main/java/fr/fuzeblocks/homeplugin/spawn/SpawnManager.java)
- Language management and /lang command: see [Language Management](https://github.com/fuzeblocks/HomePlugin/blob/main/src/main/java/fr/fuzeblocks/homeplugin/language/LanguageManager.java)
- JavaDoc (latest): [see](https://fuzeblocks.github.io/HomePlugin/)

---

## 📌 Version Badge

[![](https://jitpack.io/v/fuzeblocks/HomePlugin.svg)](https://jitpack.io/#fuzeblocks/HomePlugin)

---

## 🛠️ Maven (via JitPack)

Add the JitPack repository and dependency to your pom.xml:

```xml
<repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
</repository>

<dependency>
    <groupId>com.github.fuzeblocks</groupId>
    <artifactId>HomePlugin</artifactId>
    <version>Tag</version> <!-- Replace Tag with a release/tag -->
</dependency>
```

---

## 🛠️ Gradle

Groovy DSL:

```groovy
repositories {
    maven { url 'https://jitpack.io' }
}

dependencies {
    implementation 'com.github.fuzeblocks:HomePlugin:Tag' // Replace Tag with a release/tag
}
```

Kotlin DSL:

```kotlin
repositories {
    maven("https://jitpack.io")
}

dependencies {
    implementation("com.github.fuzeblocks:HomePlugin:Tag")
}
```

---

## ▶️ What to Read Next

- Storage managers and limits:
  - HomeManager (delegates to HomeYMLManager/HomeSQLManager)
  - HomePermissionManager (permission-based limits)
- SpawnManager for per-world spawns
- Event hooks to observe or alter Home/Spawn/TP flows