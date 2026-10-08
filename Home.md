# 🧩 HomePlugin — API Documentation

Welcome to the API documentation for **HomePlugin**, developed by **fuzeblocks**.

This documentation is intended for developers who want to:

- Build addons for HomePlugin
- Access HomePlugin managers and services
- Listen to HomePlugin events
- Integrate HomePlugin with other plugins
- Use the HomePlugin API in custom automation or server systems

HomePlugin uses a modular Maven architecture. Shared functionality is provided by the `core` module, while server- and version-specific implementations are provided by separate profile modules.

---

## 📌 Documentation scope

This page documents the HomePlugin `0.9.x` API structure.

The API is split into:

- A shared **Core API**
- A **Legacy** server profile
- Several **Modern** Paper profiles

Addon developers should normally depend on the `core` artifact and should not depend directly on a version-specific implementation unless they need platform-specific functionality.

---

## 🏗️ Project Architecture

HomePlugin is distributed as five Maven modules:

| Module | Description |
|---|---|
| `core` | Shared API, managers, events, storage logic and common functionality |
| `legacy` | Compatibility profile for Minecraft 1.14 through 1.21.11 |
| `modern-26.1.x` | Modern Paper implementation targeting Paper API 26.1.2 and newer compatible builds |
| `modern-26.2` | Modern Paper implementation targeting Paper API 26.2.0 and newer compatible builds |
| `modern-26.3` | Modern Paper implementation targeting Paper API 26.3.0 and newer compatible builds |

The module structure is defined in the project Maven build:

```text
core
profiles/legacy
profiles/modern-26.1.x
profiles/modern-26.2
profiles/modern-26.3
```

### Core API

The Core API contains the shared functionality used by HomePlugin and its platform profiles.

It includes:

- Home management
- Offline home management
- Spawn management
- Warp management
- Storage abstractions
- MySQL and YAML persistence
- Cache management
- Optional Redis integration
- Language management
- Economy integration
- Teleportation services
- RTP functionality
- TPA-related functionality
- HomePlugin events
- GUI abstractions
- Extension/plugin management
- Audience and Adventure abstractions

### Version-specific profiles

The profile modules contain implementation code that depends on a particular Minecraft or server API.

They are responsible for functionality such as:

- Inventory GUI implementations
- Paper-specific APIs
- Version-specific Bukkit or Paper behavior
- Platform-specific audience providers
- Version-specific dependency integrations

The Core API should remain as independent as possible from those implementation details.

---

## 🌐 Minecraft and Java Compatibility

HomePlugin uses different implementation profiles for different server versions.

| Profile | Compatibility |
|---|---|
| `legacy` | Minecraft `1.14` through `1.21.11` |
| `modern-26.1.x` | Paper API `26.1.2` and newer compatible builds |
| `modern-26.2` | Paper API `26.2.0` and newer compatible builds |
| `modern-26.3` | Paper API `26.3.0` and newer compatible builds |

### Java requirements

| Component | Java requirement |
|---|---|
| Core API | Java 11 or newer |
| Legacy profile | Java 11 or newer |
| Modern profiles | Java 25 or newer |

> Always use the profile compatible with the Minecraft and server platform running on your server.

The `core` module must not be installed as a standalone plugin. Server administrators should install the complete profile JAR intended for their server version.

---

## 📦 Core API Packages

The shared API is located under:

```text
fr.fuzeblocks.homeplugin.*
```

The main Core API packages include:

| Package | Purpose |
|---|---|
| `fr.fuzeblocks.homeplugin` | Main plugin class and shared plugin entry points |
| `fr.fuzeblocks.homeplugin.core.audience` | Platform-independent audience abstraction |
| `fr.fuzeblocks.homeplugin.core.back` | Back-location functionality |
| `fr.fuzeblocks.homeplugin.core.cache` | Cache management |
| `fr.fuzeblocks.homeplugin.core.database` | Database connection and table management |
| `fr.fuzeblocks.homeplugin.core.economy` | Vault economy integration |
| `fr.fuzeblocks.homeplugin.core.event` | Bukkit events exposed by HomePlugin |
| `fr.fuzeblocks.homeplugin.core.home` | Home management and home permissions |
| `fr.fuzeblocks.homeplugin.core.language` | Language management and language files |
| `fr.fuzeblocks.homeplugin.core.metrics` | Metrics integration |
| `fr.fuzeblocks.homeplugin.core.placeholder` | PlaceholderAPI integration |
| `fr.fuzeblocks.homeplugin.core.plugin` | HomePlugin extension system |
| `fr.fuzeblocks.homeplugin.core.rtp` | Random teleport request functionality |
| `fr.fuzeblocks.homeplugin.core.spawn` | Spawn management |
| `fr.fuzeblocks.homeplugin.core.status` | Status-related API functionality |
| `fr.fuzeblocks.homeplugin.core.sync` | Storage and synchronization types |
| `fr.fuzeblocks.homeplugin.core.task` | Teleportation and task functionality |
| `fr.fuzeblocks.homeplugin.core.tpa` | Teleport request functionality |
| `fr.fuzeblocks.homeplugin.core.warps` | Warp management and persistence |
| `fr.fuzeblocks.homeplugin.gui` | Platform-independent GUI API |

---

## 🧱 Main Plugin Class

The main plugin class is:

```java
fr.fuzeblocks.homeplugin.HomePlugin
```

It extends Bukkit's `JavaPlugin` class and exposes accessors for HomePlugin managers and services.

Example:

```java
import fr.fuzeblocks.homeplugin.HomePlugin;
import fr.fuzeblocks.homeplugin.core.home.HomeManager;

HomeManager homeManager = HomePlugin.getHomeManager();
```

### Common accessors

The main class exposes access to several managers:

```java
HomePlugin.getHomeManager();
HomePlugin.getHomeOfflineManager();
HomePlugin.getSpawnManager();
HomePlugin.getWarpManager();
HomePlugin.getLanguageManager();
HomePlugin.getCacheManager();
HomePlugin.getGuiManager();
HomePlugin.getInputsManager();
HomePlugin.getEconomy();
HomePlugin.getAdventure();
```

Some accessors may return `null` when the corresponding optional service is disabled, unavailable or has not yet been initialized.

> Access HomePlugin services after the plugin has been enabled. Avoid using static managers during addon class initialization.

---

## 🏠 Home API

Package:

```text
fr.fuzeblocks.homeplugin.core.home
```

The main home-management facade is:

```java
HomeManager
```

The manager abstracts the storage implementation and provides a unified API for home operations.

Depending on the active storage configuration, HomePlugin uses YAML or SQL-backed managers internally.

### Example

```java
import fr.fuzeblocks.homeplugin.HomePlugin;
import fr.fuzeblocks.homeplugin.core.home.HomeManager;
import org.bukkit.Location;
import org.bukkit.entity.Player;

HomeManager homeManager = HomePlugin.getHomeManager();

int homeCount = homeManager.getHomeNumber(player);
Location location = homeManager.getHomeLocation(player, "home");
boolean exists = homeManager.exist(player, "home");
```

### Home permission limits

The home permission API is provided by:

```java
fr.fuzeblocks.homeplugin.core.home.HomePermissionManager
```

Example:

```java
import fr.fuzeblocks.homeplugin.core.home.HomePermissionManager;

int maximumHomes = HomePermissionManager.getMaxHomes(player);
boolean canCreateHome = HomePermissionManager.canSetHome(player);
```

Home limits are determined using permissions in the following format:

```text
homeplugin.limit.<number>
```

For example:

```text
homeplugin.limit.5
```

The highest matching limit from `1` through `100` is used.

The bypass permission is:

```text
homeplugin.home.bypass
```

---

## 🧍 Offline Home API

HomePlugin also provides managers for offline player home operations.

Available managers include:

```java
HomePlugin.getHomeOfflineManager();
HomePlugin.getHomeOfflineYMLManager();
HomePlugin.getHomeOfflineSQLManager();
```

The exact manager used internally depends on the configured storage backend.

Use the unified offline manager where possible rather than depending directly on YAML or SQL implementations.

---

## 📍 Spawn API

Package:

```text
fr.fuzeblocks.homeplugin.core.spawn
```

The main spawn manager is:

```java
SpawnManager
```

Access it through:

```java
import fr.fuzeblocks.homeplugin.HomePlugin;
import fr.fuzeblocks.homeplugin.core.spawn.SpawnManager;

SpawnManager spawnManager = HomePlugin.getSpawnManager();
```

Spawn data is managed independently from the Home API.

HomePlugin supports per-world spawn management. The actual storage implementation is selected according to the configured backend.

---

## 🌀 Warp API

Package:

```text
fr.fuzeblocks.homeplugin.core.warps
```

The main warp manager is:

```java
WarpManager
```

Warp data is represented by:

```java
WarpData
```

Example:

```java
import fr.fuzeblocks.homeplugin.HomePlugin;
import fr.fuzeblocks.homeplugin.core.warps.WarpData;
import fr.fuzeblocks.homeplugin.core.warps.WarpManager;

WarpManager warpManager = HomePlugin.getWarpManager();

if (warpManager.warpExists("spawn")) {
    WarpData warp = warpManager.getWarp("spawn");
}
```

The warp API supports functionality such as:

- Creating warps
- Removing warps
- Retrieving warps
- Updating warp properties
- Configuring warp costs
- Configuring warp permissions
- Configuring warp visibility
- Managing warp icons
- Persisting warp data using YAML or SQL storage

The warp command also exposes GUI-related operations such as:

```text
/warp list
/warp modify
/warp set <name>
/warp delete <name>
/warp <name>
```

---

## 🗄️ Storage and Synchronization

Package:

```text
fr.fuzeblocks.homeplugin.core.sync
```

The active storage type is represented by:

```java
SyncMethod
```

Available values are:

```java
MYSQL
YAML
```

### YAML

`YAML` uses local files stored in the HomePlugin data folder.

This is the default storage type.

### MySQL

`MYSQL` uses a database backend for persistent storage and synchronization.

MySQL is recommended for larger servers or environments where shared database storage is required.

---

## 🔎 Detecting the Active Storage Backend

There are two supported ways to detect the active storage type.

### From the main plugin class

```java
import fr.fuzeblocks.homeplugin.HomePlugin;
import fr.fuzeblocks.homeplugin.core.sync.SyncMethod;

SyncMethod activeStorage = HomePlugin.getRegistrationType();

if (activeStorage == SyncMethod.MYSQL) {
    // MySQL storage is active
} else if (activeStorage == SyncMethod.YAML) {
    // YAML storage is active
}
```

`HomePlugin.getRegistrationType()` reads the configured storage type and returns either `SyncMethod.MYSQL` or `SyncMethod.YAML`.

If the configuration is unavailable or does not contain a valid MySQL value, HomePlugin falls back to `YAML`.

### From HomePlugin events

Some HomePlugin events expose their storage type through:

```java
SyncMethod getType()
```

Example:

```java
import fr.fuzeblocks.homeplugin.core.sync.SyncMethod;

SyncMethod activeStorage = event.getType();
```

The value may be `null` for event constructors or events that are not associated with a specific storage operation. Addons should handle that possibility when using event data.

---

## ⚡ Cache API

Package:

```text
fr.fuzeblocks.homeplugin.core.cache
```

The cache manager is available through:

```java
import fr.fuzeblocks.homeplugin.HomePlugin;
import fr.fuzeblocks.homeplugin.core.cache.CacheManager;

CacheManager cacheManager = HomePlugin.getCacheManager();
```

The cache is used by HomePlugin to improve access to frequently used data, including home and warp information.

### Redis support

HomePlugin optionally supports Redis for cache synchronization between server instances.

Redis can be accessed through:

```java
HomePlugin.getJedisPooled();
```

This method may return `null` when Redis is disabled or when the Redis connection could not be initialized.

Do not assume that Redis is always available.

---

## 🌍 Audience API

Package:

```text
fr.fuzeblocks.homeplugin.core.audience
```

The platform-independent audience contract is:

```java
AudienceProvider
```

HomePlugin loads a platform-specific implementation depending on the server environment.

The provider can be accessed through:

```java
import fr.fuzeblocks.homeplugin.HomePlugin;
import fr.fuzeblocks.homeplugin.core.audience.AudienceProvider;

AudienceProvider audience = HomePlugin.getAdventure();
```

If the plugin has already been disabled, accessing the audience provider may throw an `IllegalStateException`.

The Core API uses this abstraction to avoid coupling shared code to one particular server implementation.

---

## 🖥️ GUI API

Package:

```text
fr.fuzeblocks.homeplugin.gui
```

The platform-independent GUI API includes:

```java
GuiBridge
GuiBridgeFactory
GUIManager
```

The GUI implementation is provided by the active version-specific profile.

### GUI manager

Access the GUI manager with:

```java
import fr.fuzeblocks.homeplugin.HomePlugin;
import fr.fuzeblocks.homeplugin.gui.GUIManager;

GUIManager guiManager = HomePlugin.getGuiManager();
```

### Opening the home GUI

```java
HomePlugin.getGuiManager().openHomeGui(player);
```

### Opening warp interfaces

```java
HomePlugin.getGuiManager().openWarpListGUI(player);
HomePlugin.getGuiManager().openEditWarpGUI(player);
HomePlugin.getGuiManager().openOptionsWarpGUI(player, warpData);
HomePlugin.getGuiManager().openCostWarpGUI(player, warpData);
HomePlugin.getGuiManager().openChangeIconWarpGUI(player, warpData);
```

### Checking GUI support

```java
GUIManager guiManager = HomePlugin.getGuiManager();

if (guiManager != null && guiManager.isGuiSupported()) {
    guiManager.openHomeGui(player);
}
```

The currently supported server versions can be inspected with:

```java
List<String> supportedVersions = guiManager.supportedVersions();
```

> GUI support depends on the installed version-specific HomePlugin profile and the current server version.

---

## 💰 Economy API

Package:

```text
fr.fuzeblocks.homeplugin.core.economy
```

HomePlugin integrates with Vault-compatible economy providers.

The active economy provider can be retrieved with:

```java
import fr.fuzeblocks.homeplugin.HomePlugin;
import net.milkbowl.vault.economy.Economy;

Economy economy = HomePlugin.getEconomy();
```

The value may be `null` when:

- Vault is not installed
- No compatible economy provider is registered
- Economy support is disabled

Always check for `null` before using the economy provider.

Example:

```java
Economy economy = HomePlugin.getEconomy();

if (economy != null) {
    double balance = economy.getBalance(player);
}
```

---

## 🌍 Language API

Package:

```text
fr.fuzeblocks.homeplugin.core.language
```

The main language manager is:

```java
LanguageManager
```

Access it through:

```java
import fr.fuzeblocks.homeplugin.HomePlugin;
import fr.fuzeblocks.homeplugin.core.language.LanguageManager;

LanguageManager languageManager = HomePlugin.getLanguageManager();
```

The language manager provides access to translated messages and language file management.

Example:

```java
String message = HomePlugin.getLanguageManager()
        .getStringWithColor("Language.No-permission");

player.sendMessage(message);
```

HomePlugin includes language files for:

- French
- English
- Spanish
- Russian
- Ukrainian
- German
- Turkish

Language files can be updated or merged with:

```text
/lang update
```

---

## 🔁 Teleportation Tasks

Package:

```text
fr.fuzeblocks.homeplugin.core.task
```

The task package contains shared teleportation and task-related functionality.

HomePlugin uses task management for features such as:

- Home teleportation
- Spawn teleportation
- Warp teleportation
- Teleport warmups
- Teleport cancellation
- Teleport status tracking

The exact implementation may depend on the active profile and server version.

---

## 🎲 RTP API

Package:

```text
fr.fuzeblocks.homeplugin.core.rtp
```

The RTP package contains the shared functionality used to manage random teleport requests.

RTP availability depends on the configuration:

```yaml
Config:
  RTP:
    Enabled: true
```

RTP can also be disabled entirely through configuration.

When integrating with RTP-related functionality, addons should verify that the feature is enabled before attempting to use it.

---

## 📡 TPA API

Package:

```text
fr.fuzeblocks.homeplugin.core.tpa
```

The TPA package contains functionality related to teleport requests between players.

The available player commands include:

```text
/tpa <player>
/tpaccept <player>
/tpdeny <player>
```

TPA functionality can be enabled or disabled through the HomePlugin configuration.

---

## 📣 Events

Package:

```text
fr.fuzeblocks.homeplugin.core.event
```

HomePlugin exposes Bukkit events for several plugin actions, including:

- Home operations
- Spawn operations
- RTP operations
- Teleportation actions
- TPA-related operations

Events can be registered like any other Bukkit event:

```java
import org.bukkit.event.EventHandler;
import org.bukkit.event.Listener;

public final class HomePluginListener implements Listener {

    @EventHandler
    public void onHomePluginEvent(/* HomePlugin event */ event) {
        // Handle the event
    }
}
```

Register the listener from your addon:

```java
getServer().getPluginManager()
        .registerEvents(new HomePluginListener(), this);
```

### Event cancellation

Events that implement Bukkit's cancellable event contract may be cancelled:

```java
if (event instanceof Cancellable cancellable) {
    cancellable.setCancelled(true);
}
```

Always check the specific event class and its JavaDoc before relying on cancellation behavior.

### Event storage type

Events associated with a storage operation may expose:

```java
SyncMethod getType()
```

Example:

```java
SyncMethod storage = event.getType();

if (storage == SyncMethod.MYSQL) {
    // Handle MySQL-related behavior
}
```

The returned value may be `null` for events that do not correspond to a specific storage operation.

---

## 🧩 HomePlugin Extensions

Package:

```text
fr.fuzeblocks.homeplugin.core.plugin
```

HomePlugin contains an extension system for HomePlugin modules.

The main plugin class exposes the extension manager through its internal plugin management system.

Extensions are initialized shortly after HomePlugin has been enabled. Addons that depend on HomePlugin should therefore wait until HomePlugin has completed its initialization.

Use Bukkit's plugin lifecycle and dependency declarations to ensure the correct load order.

---

## 📥 Importing the API with Maven

HomePlugin publishes the Core API through the official GitHub Pages Maven repository.

### 1. Choose an available version

Open the Core Maven directory:

[View available Core API versions](https://github.com/fuzeblocks/HomePlugin/tree/gh-pages/maven/fr/fuzeblocks/homeplugin/core)

The directory contains the versions currently published by HomePlugin.

For example:

```text
0.9.0-SNAPSHOT
```

If another version is added later, use the version directory shown there instead of copying the example version from this documentation.

For the currently published snapshot, the Maven metadata is also available here:

[Core Maven metadata](https://fuzeblocks.github.io/HomePlugin/maven/fr/fuzeblocks/homeplugin/core/maven-metadata.xml)

### 2. Add the official repository

Add the following repository to your Maven project:

```xml
<repositories>
    <repository>
        <id>homeplugin-pages</id>
        <url>https://fuzeblocks.github.io/HomePlugin/maven/</url>
        <snapshots>
            <enabled>true</enabled>
            <updatePolicy>always</updatePolicy>
        </snapshots>
    </repository>
</repositories>
```

### 3. Add the Core dependency

```xml
<dependencies>
    <dependency>
        <groupId>fr.fuzeblocks.homeplugin</groupId>
        <artifactId>core</artifactId>
        <version>0.9.0-SNAPSHOT</version>
        <scope>provided</scope>
    </dependency>
</dependencies>
```

Replace `0.9.0-SNAPSHOT` with the version selected from the official Maven directory.

### Why use `provided`?

HomePlugin Core is supplied by the HomePlugin installation on the server.

Your addon should not package another copy of HomePlugin Core into its own JAR. Using `provided` prevents:

- Duplicate HomePlugin classes
- Class-loading conflicts
- Incompatible API copies
- Unexpected manager or event behavior

---

## 📦 Importing the API with Gradle

### Groovy DSL

In `settings.gradle`:

```groovy
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)

    repositories {
        mavenCentral()

        maven {
            url = uri('https://fuzeblocks.github.io/HomePlugin/maven/')
        }
    }
}
```

In `build.gradle`:

```groovy
dependencies {
    compileOnly 'fr.fuzeblocks.homeplugin:core:0.9.0-SNAPSHOT'
}
```

Replace `0.9.0-SNAPSHOT` with the version selected from the official Maven directory.

### Kotlin DSL

In `settings.gradle.kts`:

```kotlin
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)

    repositories {
        mavenCentral()
        maven("https://fuzeblocks.github.io/HomePlugin/maven/")
    }
}
```

In `build.gradle.kts`:

```kotlin
dependencies {
    compileOnly("fr.fuzeblocks.homeplugin:core:0.9.0-SNAPSHOT")
}
```

Replace `0.9.0-SNAPSHOT` with the version selected from the official Maven directory.

---

## 📌 Maven Coordinates

The Core API uses the following Maven coordinates:

```text
Group ID:    fr.fuzeblocks.homeplugin
Artifact ID: core
Version:     <selected-version>
```

Example:

```text
fr.fuzeblocks.homeplugin:core:0.9.0-SNAPSHOT
```

The version must match an available directory in:

```text
maven/fr/fuzeblocks/homeplugin/core/
```

---

## 📚 Quick Links

### Source Code

- [HomePlugin repository](https://github.com/fuzeblocks/HomePlugin)
- [Core API source](https://github.com/fuzeblocks/HomePlugin/tree/main/core/src/main/java/fr/fuzeblocks/homeplugin)
- [Core API packages](https://github.com/fuzeblocks/HomePlugin/tree/main/core/src/main/java/fr/fuzeblocks/homeplugin/core)
- [Main `HomePlugin` class](https://github.com/fuzeblocks/HomePlugin/blob/main/core/src/main/java/fr/fuzeblocks/homeplugin/HomePlugin.java)
- [Plugin descriptor](https://github.com/fuzeblocks/HomePlugin/blob/main/core/src/main/resources/plugin.yml)
- [Core Maven POM](https://github.com/fuzeblocks/HomePlugin/blob/main/core/pom.xml)

### Core Managers

- [HomeManager](https://github.com/fuzeblocks/HomePlugin/blob/main/core/src/main/java/fr/fuzeblocks/homeplugin/core/home/HomeManager.java)
- [HomePermissionManager](https://github.com/fuzeblocks/HomePlugin/blob/main/core/src/main/java/fr/fuzeblocks/homeplugin/core/home/HomePermissionManager.java)
- [SpawnManager](https://github.com/fuzeblocks/HomePlugin/blob/main/core/src/main/java/fr/fuzeblocks/homeplugin/core/spawn/SpawnManager.java)
- [WarpManager](https://github.com/fuzeblocks/HomePlugin/blob/main/core/src/main/java/fr/fuzeblocks/homeplugin/core/warps/WarpManager.java)
- [LanguageManager](https://github.com/fuzeblocks/HomePlugin/blob/main/core/src/main/java/fr/fuzeblocks/homeplugin/core/language/LanguageManager.java)
- [CacheManager](https://github.com/fuzeblocks/HomePlugin/blob/main/core/src/main/java/fr/fuzeblocks/homeplugin/core/cache/CacheManager.java)
- [SyncMethod](https://github.com/fuzeblocks/HomePlugin/blob/main/core/src/main/java/fr/fuzeblocks/homeplugin/core/sync/SyncMethod.java)

### Events and GUI

- [Events package](https://github.com/fuzeblocks/HomePlugin/tree/main/core/src/main/java/fr/fuzeblocks/homeplugin/core/event)
- [GUI API package](https://github.com/fuzeblocks/HomePlugin/tree/main/core/src/main/java/fr/fuzeblocks/homeplugin/gui)
- [GuiBridge](https://github.com/fuzeblocks/HomePlugin/blob/main/core/src/main/java/fr/fuzeblocks/homeplugin/gui/GuiBridge.java)
- [GUIManager](https://github.com/fuzeblocks/HomePlugin/blob/main/core/src/main/java/fr/fuzeblocks/homeplugin/gui/GUIManager.java)

### Maven Repository

- [Available Core versions](https://github.com/fuzeblocks/HomePlugin/tree/gh-pages/maven/fr/fuzeblocks/homeplugin/core)
- [Core Maven metadata](https://fuzeblocks.github.io/HomePlugin/maven/fr/fuzeblocks/homeplugin/core/maven-metadata.xml)
- [Official Maven repository](https://fuzeblocks.github.io/HomePlugin/maven/)

### JavaDoc and Releases

- [Generated JavaDoc](https://fuzeblocks.github.io/HomePlugin/apidocs/)
- [HomePlugin releases](https://github.com/fuzeblocks/HomePlugin/releases)
- [HomePlugin README](https://github.com/fuzeblocks/HomePlugin/blob/main/README.md)

---

## 📥 Installing HomePlugin

This section is for server administrators rather than addon developers.

1. Open the [HomePlugin Releases](https://github.com/fuzeblocks/HomePlugin/releases) page.
2. Select the profile compatible with your server.
3. Download the complete profile JAR.
4. Place the JAR in the server's `plugins/` directory.
5. Start or restart the server.
6. Configure `plugins/HomePlugin/config.yml`.

### Important

Do not install the `core` Maven artifact as a standalone plugin.

The Core artifact is a shared library and API module. The installed server plugin must be one of the complete profile implementations:

```text
legacy
modern-26.1.x
modern-26.2
modern-26.3
```

The exact release file name may vary depending on the published release.

---

## ⚙️ Plugin Lifecycle and Integration Advice

Addon developers should follow these recommendations:

- Declare HomePlugin as a dependency or soft dependency when appropriate.
- Access HomePlugin managers after HomePlugin has been enabled.
- Do not initialize static references to HomePlugin managers too early.
- Check optional services such as Vault, Redis and PlaceholderAPI before using them.
- Do not package the HomePlugin Core API inside your own addon JAR.
- Use the unified managers instead of directly depending on YAML or SQL implementations.
- Use the version-specific GUI implementation only when platform-specific GUI behavior is required.
- Check for `null` when accessing optional managers or services.
- Check event JavaDoc before relying on cancellation or storage-type behavior.

Example `plugin.yml` dependency declaration:

```yaml
name: MyHomeAddon
version: 1.0.0
main: com.example.myhomeaddon.MyHomeAddon
api-version: '1.14'

depend:
  - HomePlugin
```

Use `softdepend` instead of `depend` if your addon can operate without HomePlugin:

```yaml
softdepend:
  - HomePlugin
```

---

## ⚠️ API Stability Notes

HomePlugin's Core API is designed to provide shared functionality across multiple server profiles.

However:

- Server-specific behavior may differ between profiles.
- GUI behavior is implemented by version-specific modules.
- Some services are optional.
- Some events may expose a `null` storage type.
- Internal implementation classes may change between releases.
- Addons should prefer public managers and interfaces over implementation-specific classes.

Prefer:

```java
HomePlugin.getHomeManager();
```

over directly constructing or accessing a YAML- or SQL-specific manager unless your integration specifically requires that implementation.

---

## 📝 Version Information

This page documents the HomePlugin `0.9.x` modular API.

The currently published Core Maven version can be checked in the official Maven directory:

[HomePlugin Core Maven versions](https://github.com/fuzeblocks/HomePlugin/tree/gh-pages/maven/fr/fuzeblocks/homeplugin/core)

Do not hard-code a version from this page indefinitely. Always verify the available version directory before publishing your addon.

---

## 📖 Additional Resources

- [GitHub repository](https://github.com/fuzeblocks/HomePlugin)
- [Releases](https://github.com/fuzeblocks/HomePlugin/releases)
- [Issues](https://github.com/fuzeblocks/HomePlugin/issues)
- [Discussions](https://github.com/fuzeblocks/HomePlugin/discussions)
- [Official Maven repository](https://fuzeblocks.github.io/HomePlugin/maven/)
- [Generated JavaDoc](https://fuzeblocks.github.io/HomePlugin/apidocs/)
- [Modrinth page](https://modrinth.com/plugin/homeplugin)

---

## 🤝 Contributing

Contributions, bug reports and API feedback are welcome.

Before submitting a change:

1. Check the existing source code and documentation.
2. Confirm that the change works with the relevant profile.
3. Test the addon or integration on the intended server version.
4. Update the documentation when public API behavior changes.
5. Open an issue or pull request in the [HomePlugin repository](https://github.com/fuzeblocks/HomePlugin).

---

**HomePlugin is developed by [fuzeblocks](https://github.com/fuzeblocks).**