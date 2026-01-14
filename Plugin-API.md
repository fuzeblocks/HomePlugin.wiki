# Internal Plugin API – `fr.fuzeblocks.homeplugin.plugin`

This document describes the **internal plugin API** defined in the package `fr.fuzeblocks.homeplugin.plugin`, based exactly on the code you provided.

The package contains three types:

- `HomePlugin` – the core plugin contract your integrations must implement.
- `PluginLoader` – an interface describing how `HomePlugin` instances are managed.
- `PluginManager` – the default singleton implementation of `PluginLoader`.

---

## `HomePlugin` interface

```java
package fr.fuzeblocks.homeplugin.plugin;

/**
 * The interface Home plugin.
 */
public interface HomePlugin {
    /**
     * Gets name.
     *
     * @return the name
     */
    String getName();

    /**
     * Gets version.
     *
     * @return the version
     */
    String getVersion();

    /**
     * Gets author.
     *
     * @return the author
     */
    String getAuthor();

    /**
     * Get authors string [ ].
     *
     * @return the string [ ]
     */
    String[] getAuthors();

    /**
     * Initialize the plugin.
     */
    void initialize();

    /**
     * Stop the plugin and perform any necessary cleanup.
     */
    void stop();

}
```

### Purpose

`HomePlugin` represents a **HomePlugin-compatible extension**.  
Any module that wants to be treated as a “plugin” by this system must implement this interface.

It provides:

- **Metadata** about the plugin (name, version, authors).
- **Lifecycle hooks** (initialize, stop) that are called by whatever code manages plugins (for example, your main plugin or a bootstrap class).

### Method details

- `String getName()`  
  Returns the human‑readable name of the plugin.

- `String getVersion()`  
  Returns the version of the plugin as a string (e.g. `"1.0.0"`).

- `String getAuthor()`  
  Returns the primary author of the plugin.

- `String[] getAuthors()`  
  Returns an array of authors/contributors.  
  This can include the main author and any additional contributors.

- `void initialize()`  
  Called when the plugin should **start up**:
  - register listeners/commands,
  - allocate resources,
  - load configuration/data, etc.

- `void stop()`  
  Called when the plugin should **shut down**:
  - unregister listeners/commands,
  - save pending data,
  - free resources.

> The interface does not define *who* calls these methods or *when* they are called; this is controlled by the code that uses the API.

### Example implementation

```java
package my.plugin;

import fr.fuzeblocks.homeplugin.plugin.HomePlugin;

public class ExampleHomePlugin implements HomePlugin {

    @Override
    public String getName() {
        return "ExampleHomePlugin";
    }

    @Override
    public String getVersion() {
        return "1.0.0";
    }

    @Override
    public String getAuthor() {
        return "fuzeblocks";
    }

    @Override
    public String[] getAuthors() {
        return new String[] { "fuzeblocks" };
    }

    @Override
    public void initialize() {
        // Startup logic here
    }

    @Override
    public void stop() {
        // Cleanup logic here
    }
}
```

---

## `PluginLoader` interface

```java
package fr.fuzeblocks.homeplugin.plugin;

import java.util.List;

/**
 * The interface Plugin loader.
 */
public interface PluginLoader {
    /**
     * Load plugin.
     *
     * @param homePlugin the home plugin
     */
    void loadPlugin(HomePlugin homePlugin);

    /**
     * Gets home plugin.
     *
     * @return the home plugin
     */
    List<HomePlugin> getHomePlugin();

    /**
     * Unregister plugin.
     *
     * @param homePlugin the home plugin
     */
    void unregisterPlugin(HomePlugin homePlugin);
}
```

### Purpose

`PluginLoader` defines how `HomePlugin` instances are **managed**:

- **Load** a plugin (register an instance),
- **List** all currently loaded plugins,
- **Unregister** a plugin.

It is an abstraction that can have multiple implementations; the default one provided in this package is `PluginManager`.

### Method details

- `void loadPlugin(HomePlugin homePlugin)`  
  Register the given `homePlugin` instance with the loader.

- `List<HomePlugin> getHomePlugin()`  
  Returns the list of all currently registered `HomePlugin` instances.

- `void unregisterPlugin(HomePlugin homePlugin)`  
  Remove the given `homePlugin` instance from the loader.

> This interface **does not** enforce any lifecycle calls. If you want to call `initialize()` or `stop()`, you must do so explicitly in your own orchestration code.

---

## `PluginManager` class

```java
package fr.fuzeblocks.homeplugin.plugin;

import java.util.ArrayList;
import java.util.List;

/**
 * The type Plugin manager.
 */
public class PluginManager implements PluginLoader {
    private static PluginManager pluginManager = null;
    private static final List<fr.fuzeblocks.homeplugin.plugin.HomePlugin> homePlugins = new ArrayList<>();

    /**
     * Gets instance.
     *
     * @return the instance
     */
    public static PluginManager getInstance() {
        if (pluginManager == null) {
            pluginManager = new PluginManager();
        }
        return pluginManager;
    }

    @Override
    public void loadPlugin(HomePlugin homePlugin) {
        homePlugins.add(homePlugin);
    }

    @Override
    public List<HomePlugin> getHomePlugin() {
        return homePlugins;
    }

    @Override
    public void unregisterPlugin(fr.fuzeblocks.homeplugin.plugin.HomePlugin homePlugin) {
        homePlugins.remove(homePlugin);
    }
}
```

### Purpose

`PluginManager` is the **default implementation** of `PluginLoader` and acts as a **global registry** of `HomePlugin` instances.

Characteristics:

- **Singleton**: `getInstance()` returns a single `PluginManager` for the whole JVM.
- **In‑memory registry**: uses a static `List<HomePlugin>` to store loaded plugins.
- **Simple management operations**: add (`loadPlugin`), list (`getHomePlugin`), and remove (`unregisterPlugin`).

### Singleton access

- `public static PluginManager getInstance()`  
  Returns the singleton `PluginManager`.  
  The instance is created lazily the first time `getInstance()` is called.

> There is no synchronization; if you use this in a multi‑threaded context, add your own synchronization around access if needed.

### Internal storage

- `private static final List<HomePlugin> homePlugins = new ArrayList<>();`  

All operations act on this list:

- `loadPlugin(HomePlugin homePlugin)` → `homePlugins.add(homePlugin);`
- `getHomePlugin()` → `return homePlugins;`
- `unregisterPlugin(HomePlugin homePlugin)` → `homePlugins.remove(homePlugin);`

Notes:

- The list is **global and mutable**.
- `getHomePlugin()` exposes the actual list, so external code can modify it directly.

### Example usage

#### Registering and initializing a plugin

```java
import fr.fuzeblocks.homeplugin.plugin.HomePlugin;
import fr.fuzeblocks.homeplugin.plugin.PluginManager;

public class Bootstrap {

    public void enable() {
        HomePlugin plugin = new ExampleHomePlugin();

        PluginManager manager = PluginManager.getInstance();
        manager.loadPlugin(plugin);

        // Explicit lifecycle call
        plugin.initialize();
    }
}
```

#### Stopping and unregistering a plugin

```java
PluginManager manager = PluginManager.getInstance();

for (HomePlugin plugin : manager.getHomePlugin()) {
    if ("ExampleHomePlugin".equals(plugin.getName())) {
        plugin.stop(); // cleanup
        manager.unregisterPlugin(plugin);
        break;
    }
}
```

#### Listing plugins

```java
PluginManager manager = PluginManager.getInstance();
for (HomePlugin plugin : manager.getHomePlugin()) {
    System.out.println(plugin.getName() + " v" + plugin.getVersion());
}
```

---

## Behaviour and Limitations

Based strictly on the code you provided:

- The API is **purely in‑memory and Java‑only**:
  - No persistence of the plugin list across restarts.
  - No configuration format is defined here.

- **Lifecycle is manual**:
  - `PluginManager` and `PluginLoader` do not automatically call `initialize()` or `stop()`.  
    Whatever loads plugins must call these at the appropriate times.

- **No concurrency guarantees**:
  - There is no synchronization around `homePlugins` or `getInstance()`.
  - If you modify plugins from multiple threads, you must add your own locking.

- **Direct access to internal list**:
  - `getHomePlugin()` returns the actual internal `ArrayList`.
  - External modifications to this list will directly change the manager’s state.

---

## Summary

The internal plugin API in `fr.fuzeblocks.homeplugin.plugin` defines:

- A simple **plugin contract** (`HomePlugin`) with:
  - identity (name, version, authors),
  - lifecycle hooks (`initialize`, `stop`).

- A **loader abstraction** (`PluginLoader`) with:
  - `loadPlugin`, `getHomePlugin`, `unregisterPlugin`.

- A **default global implementation** (`PluginManager`) that:
  - acts as a singleton,
  - stores plugins in a static `ArrayList`,
  - provides basic registration and lookup.

This is the complete description of the package as you wrote it; no extra methods or flags are assumed.