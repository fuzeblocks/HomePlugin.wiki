# 🧩 HomePlugin – API Documentation

Welcome to the API documentation for **HomePlugin**, developed by **fuzeblocks**.

This documentation is intended for developers building addons, integrating HomePlugin with other plugins, or interacting with its API for custom integrations and automation.

> **HomePlugin 0.9** introduces a new modular architecture focused on compatibility, stability, and version-aware implementations.

---

## 🏗️ Project Architecture

Starting with **0.9**, HomePlugin uses a modular architecture designed to support different Minecraft versions and their respective APIs.

The project is split into **5 Maven modules**, separating shared functionality from version-specific implementations and allowing the project to use the appropriate dependencies for each supported Minecraft version.

This architecture replaces the previous single-implementation approach and makes future Minecraft compatibility updates easier to maintain.

### Core API
The shared HomePlugin logic and public API are provided by the core module.

This includes components such as:
* Managers
* Events
* Storage backends
* Synchronization
* Cache
* Economy integration
* Language management
* Teleportation tasks
* RTP requests
* Warp management
* Platform-independent API interfaces

Addon developers should depend on the **Core API module** rather than directly depending on a version-specific implementation.

### Version-Specific Modules
The remaining modules provide Minecraft/API-specific implementations.
These modules are responsible for functionality that depends on a particular Minecraft or server API version.

The modular structure allows HomePlugin to select compatible dependencies and implementations for the supported Minecraft versions instead of forcing a single implementation across all versions.

---

## 🌐 Minecraft Compatibility

HomePlugin 0.9 introduces a version-aware architecture designed to support Minecraft versions from:

```text
1.14 → 26.3

```

Compatibility is handled through the project's modular structure, allowing version-specific dependencies and implementations where required.

This architecture is intended to improve compatibility across:

* Older Minecraft servers
* Modern Minecraft servers
* Different Bukkit/Spigot/Paper API versions
* APIs containing version-specific changes

> The exact feature availability may depend on the Minecraft version and the corresponding platform implementation.

---

## 📦 Core API Packages

The shared HomePlugin API is located under:

```text
fr.fuzeblocks.homeplugin.*

```

The Core API contains the functionality that can be shared across the supported Minecraft versions.

---

### Main Plugin Class

`fr.fuzeblocks.homeplugin.HomePlugin`

The main HomePlugin class provides access to the plugin's shared functionality and registration state.

---

### Events

`fr.fuzeblocks.homeplugin.core.event`

Contains the Bukkit events exposed by HomePlugin.

These events cover functionality such as:

* Homes
* Spawn
* RTP
* Teleportation tasks
* TPA

HomePlugin events expose the active storage backend through:

```java
SyncMethod getType()

```

This allows integrations to determine whether HomePlugin is currently using YAML or MySQL storage.

---

### Homes

`fr.fuzeblocks.homeplugin.core.home`

Provides the unified home-management API.

The main facade is:

```text
HomeManager

```

The manager abstracts the underlying storage implementation and delegates operations to the appropriate backend.

---

### Spawn

`fr.fuzeblocks.homeplugin.core.spawn`

Provides unified spawn management through:

```text
SpawnManager

```

Spawn operations are handled independently of the underlying storage implementation.

---

### Language

`fr.fuzeblocks.homeplugin.core.language`

Contains the language API and language-management functionality, including:

* `LanguageManager`
* Language merge/update functionality
* `/lang` command support

---

### Synchronization & Storage

`fr.fuzeblocks.homeplugin.core.sync`

Contains:

```text
SyncMethod

```

Possible values include:

```text
MYSQL
YAML

```

* **`MYSQL`** — HomePlugin uses MySQL for persistence and synchronization.
* **`YAML`** — HomePlugin uses local YAML files.

---

### Cache

`fr.fuzeblocks.homeplugin.core.cache`

Contains:

```text
CacheManager

```

The cache system provides the functionality used by HomePlugin for managing cached data.
Depending on the configured implementation, the cache can use Redis or in-memory storage.

---

### Teleportation Tasks

`fr.fuzeblocks.homeplugin.core.task`

Contains the unified task-management functionality used for teleportation requests and related operations.

---

### RTP

`fr.fuzeblocks.homeplugin.core.rtp`

Provides the request store used to manage RTP requests through the cache.

---

### Warps

`fr.fuzeblocks.homeplugin.core.warps`

Contains the warp-management API, including:

* `WarpManager`
* `WarpData`
* SQL/YAML handling
* Input and persistence logic

---

### Economy

`fr.fuzeblocks.homeplugin.core.economy`

Contains:

```text
EconomyManager

```

This provides the Vault-backed economy integration used by HomePlugin.

---

### Audience

`fr.fuzeblocks.homeplugin.core.audience`

Contains the platform-independent:

```text
AudienceProvider

```

Platform-specific implementations are provided by the appropriate version/platform module.
This abstraction prevents the Core API from being tightly coupled to a specific server implementation.

---

### GUI API

`fr.fuzeblocks.homeplugin.gui`

Provides the platform-independent GUI contract:

* `GuiBridge`
* `GuiBridgeFactory`
* `GUIManager`

The actual GUI implementation is provided by the appropriate version-specific module.
This allows integrations to work with the GUI API without directly depending on a particular Minecraft implementation.

---

## 🔁 Detecting the Active Backend

There are two ways to determine which storage/synchronization backend HomePlugin is currently using.

### From a HomePlugin Event

HomePlugin events expose:

```java
SyncMethod getType()

```

For example:

```java
SyncMethod active = event.getType();

```

### Globally

The active backend can also be retrieved from the main plugin class:

```java
import fr.fuzeblocks.homeplugin.HomePlugin;
import fr.fuzeblocks.homeplugin.core.sync.SyncMethod;

SyncMethod active = HomePlugin.getRegistrationType();

if (active == SyncMethod.MYSQL) {
    // Use database-friendly strategies
} else if (active == SyncMethod.YAML) {
    // Use local-storage strategies
}

```

This can be useful when an addon needs to adapt its behavior depending on whether HomePlugin is using MySQL synchronization or local YAML storage.

---

## 🔗 Quick Links

### Core API

* [[Events](https://github.com/fuzeblocks/HomePlugin/tree/main/core/src/main/java/fr/fuzeblocks/homeplugin/core/event)](https://github.com/fuzeblocks/[HomePlugin](https://github.com/fuzeblocks/HomePlugin/blob/main/core/src/main/java/fr/fuzeblocks/homeplugin/HomePlugin.java)/tree/main/core/src/main/java/fr/fuzeblocks/homeplugin/core/event)
* [HomePlugin](https://github.com/fuzeblocks/HomePlugin/blob/main/core/src/main/java/fr/fuzeblocks/homeplugin/HomePlugin.java)
* [[Home Managers](https://github.com/fuzeblocks/HomePlugin/blob/main/core/src/main/java/fr/fuzeblocks/homeplugin/core/home/HomeManager.java)](https://github.com/fuzeblocks/HomePlugin/blob/main/core/src/main/java/fr/fuzeblocks/homeplugin/core/home/HomeManager.java)
* [[Spawn Managers](https://github.com/fuzeblocks/HomePlugin/blob/main/core/src/main/java/fr/fuzeblocks/homeplugin/core/spawn/SpawnManager.java)](https://github.com/fuzeblocks/HomePlugin/blob/main/core/src/main/java/fr/fuzeblocks/homeplugin/core/spawn/SpawnManager.java)
* [[Warp Managers](https://github.com/fuzeblocks/HomePlugin/blob/main/core/src/main/java/fr/fuzeblocks/homeplugin/core/warps/WarpManager.java)](https://github.com/fuzeblocks/HomePlugin/blob/main/core/src/main/java/fr/fuzeblocks/homeplugin/core/warps/WarpManager.java)
* [[Language Management](https://github.com/fuzeblocks/HomePlugin/blob/main/core/src/main/java/fr/fuzeblocks/homeplugin/core/language/LanguageManager.java)](https://github.com/fuzeblocks/HomePlugin/blob/main/core/src/main/java/fr/fuzeblocks/homeplugin/core/language/LanguageManager.java)
* [[GuiBridge](https://github.com/fuzeblocks/HomePlugin/blob/main/core/src/main/java/fr/fuzeblocks/homeplugin/gui/GuiBridge.java)](https://github.com/fuzeblocks/HomePlugin/blob/main/core/src/main/java/fr/fuzeblocks/homeplugin/gui/GuiBridge.java)

### JavaDoc

* [[HomePlugin JavaDoc](https://fuzeblocks.github.io/HomePlugin/apidocs/)](https://fuzeblocks.github.io/HomePlugin/apidocs/)

---

## 📌 Version & Build Status

> [!WARNING]
> **JitPack is DEPRECATED and currently unable to build and distribute the project due to Java incompatibility.**
> Use the **official GitHub Pages Maven repository** instead.

---

## 🛠️ Maven — Official Repository (Recommended)

Addon developers should depend on the **Core API** module using the official GitHub Pages Maven repository.

Add the repository:

```xml
<repository>
    <id>homeplugin-pages</id>
    <url>[https://fuzeblocks.github.io/HomePlugin/maven](https://fuzeblocks.github.io/HomePlugin/maven)</url>
    <snapshots>
        <enabled>true</enabled>
        <updatePolicy>always</updatePolicy>
    </snapshots>
</repository>

```

Then add the Core dependency:

```xml
<dependency>
    <groupId>fr.fuzeblocks.homeplugin</groupId>
    <artifactId>core</artifactId>
    <version>0.9.0-SNAPSHOT</version>
    <scope>provided</scope>
</dependency>

```

---

## 🛠️ Maven — JitPack (DEPRECATED ⚠️)

> [!WARNING]
> JitPack is **deprecated** and currently unavailable due to Java compatibility issues. The configuration below is kept for legacy reference only.

Add the JitPack repository:

```xml
<repository>
    <id>jitpack.io</id>
    <url>[https://jitpack.io](https://jitpack.io)</url>
</repository>

```

Then add the Core dependency:

```xml
<dependency>
    <groupId>com.github.fuzeblocks.HomePlugin</groupId>
    <artifactId>core</artifactId>
    <version>Tag</version>
    <scope>provided</scope>
</dependency>

```

### Why `provided`?

HomePlugin's Core API is supplied by the installed HomePlugin implementation at runtime.
Your addon should therefore avoid packaging another copy of HomePlugin Core into its own JAR.
This prevents duplicate classes and potential version conflicts.

---

## 🛠️ Gradle

### Groovy DSL

In `settings.gradle`:

```groovy
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        mavenCentral()
        maven { url '[https://fuzeblocks.github.io/HomePlugin/maven](https://fuzeblocks.github.io/HomePlugin/maven)' }
        // JitPack (DEPRECATED)
        // maven { url '[https://jitpack.io](https://jitpack.io)' }
    }
}

```

In `build.gradle`:

```groovy
dependencies {
    compileOnly 'fr.fuzeblocks.homeplugin:core:0.9.0-SNAPSHOT'
}

```

---

### Kotlin DSL

In `settings.gradle.kts`:

```kotlin
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        mavenCentral()
        maven("[https://fuzeblocks.github.io/HomePlugin/maven](https://fuzeblocks.github.io/HomePlugin/maven)")
        // JitPack (DEPRECATED)
        // maven("[https://jitpack.io](https://jitpack.io)")
    }
}

```

In `build.gradle.kts`:

```kotlin
dependencies {
    compileOnly("fr.fuzeblocks.homeplugin:core:0.9.0-SNAPSHOT")
}

```

---

## 📥 Installing HomePlugin

### For Server Administrators

Server administrators should install the **appropriate version-specific HomePlugin JAR** for their Minecraft/server version.
Do not install the Core module as a standalone plugin.

Download the appropriate release from the [[HomePlugin Releases](https://github.com/fuzeblocks/HomePlugin/releases)](https://github.com/fuzeblocks/HomePlugin/releases) page.

The version-specific plugin package contains the required HomePlugin Core functionality and the implementation required for the target Minecraft/server API.

Place the appropriate JAR in:

```text
plugins/

```

directory.

> The exact artifact name depends on the version-specific module and the Minecraft version targeted by the release.

---

## ⚠️ Upgrading from 0.8.8

If you are currently running **HomePlugin 0.8.8**, upgrading to **0.9 is strongly recommended**.

Version `0.8.8` introduced major architectural changes but also contained compatibility and stability issues that could prevent parts of the plugin from functioning correctly.

HomePlugin 0.9 replaces the previous architecture with a version-aware modular structure designed to provide:

* Better Minecraft version compatibility
* More reliable platform-specific implementations
* Improved dependency compatibility
* Better separation between shared and version-specific code
* Easier future compatibility updates

---

## ▶️ What to Read Next

For addon development, the following components are good starting points:

* **`HomeManager`**
* Unified home-management facade
* Storage abstraction


* **`HomePermissionManager`**
* Permission-based home limits


* **`SpawnManager`**
* Per-world spawn management


* **HomePlugin Events**
* Observe Home, Spawn, RTP, TPA, and teleportation-related operations


* **`GuiBridge`**
* Platform-independent GUI integration


* **`WarpManager`**
* Warp creation, retrieval, and persistence


* **`LanguageManager`**
* Language management and `/lang` integration



---

## 📚 Additional Resources

* [[GitHub Repository](https://github.com/fuzeblocks/HomePlugin)](https://github.com/fuzeblocks/HomePlugin)
* [[Releases](https://github.com/fuzeblocks/HomePlugin/releases)](https://github.com/fuzeblocks/HomePlugin/releases)
* [[Maven Repository](https://fuzeblocks.github.io/HomePlugin/maven)](https://fuzeblocks.github.io/HomePlugin/maven)
* [[Generated JavaDoc](https://fuzeblocks.github.io/HomePlugin/apidocs/)](https://fuzeblocks.github.io/HomePlugin/apidocs/)

---

## 📝 Version Information

**Current documentation:** HomePlugin `0.9`

**Release:** [[0.8.8...0.8.9](https://github.com/fuzeblocks/HomePlugin/compare/0.8.9...0.9)](https://github.com/fuzeblocks/HomePlugin/compare/0.8.9...0.9)

HomePlugin 0.9 is a corrective release focused on **compatibility, stability, and version-aware architecture**.
