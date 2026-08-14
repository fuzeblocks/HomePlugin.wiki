# Internal Plugin API – `fr.fuzeblocks.homeplugin.core.plugin.HomePlugin`

This document describes the **internal plugin API** defined in the package `fr.fuzeblocks.homeplugin.core.plugin.HomePlugin`, based on the code you provided, including how the core plugin **automatically calls** lifecycle methods.

The package contains three types:

- `HomePlugin` – the core plugin contract your extensions must implement.
- `PluginLoader` – interface describing how `HomePlugin` instances are managed.
- `PluginManager` – default singleton implementation of `PluginLoader`.

Additionally, the core plugin code (outside this package) contains methods that automatically call `initialize()` and `stop()` on all registered `HomePlugin` instances; these are documented below because they are part of the effective behavior of the API.

---

## `HomePlugin` interface

```java
package fr.fuzeblocks.homeplugin.core.plugin;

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
Any extension module that wants to integrate with the core must implement this interface.

An implementation must:

- Expose **metadata**:
  - `getName()`: human‑readable name of the extension.
  - `getVersion()`: version string.
  - `getAuthor()`: primary author.
  - `getAuthors()`: all authors/contributors.

- Provide **lifecycle hooks**:
  - `initialize()`: called when the extension is started.
  - `stop()`: called when the extension is stopped.

### Important behavior: automatic lifecycle calls

Even though `HomePlugin` itself just defines methods, the **core plugin** automatically invokes them using the following methods (in your main plugin class):

```java
private void initPluginFunc() {
    for (fr.fuzeblocks.homeplugin.plugin.HomePlugin plug : pluginManager.getHomePlugin()) {
        if (plug != null) {
            try {
                plug.initialize();
                getLogger().info(plug.getName() + " plugin initialized.");
            } catch (Exception e) {
                getLogger().warning("Failed to initialize plugin extension: " + e.getMessage());
            }
        }
    }
}

private void stopPluginFunc() {
    for (fr.fuzeblocks.homeplugin.plugin.HomePlugin plug : pluginManager.getHomePlugin()) {
        if (plug != null) {
            try {
                plug.stop();
            } catch (Exception e) {
                getLogger().warning("Failed to stop plugin extension: " + e.getMessage());
            }
        }
    }
}
```

This means:

- Once your `HomePlugin` implementation is registered in `PluginManager`:
  - The core will call `initialize()` on it (typically during plugin enable/start).
  - The core will call `stop()` on it (typically during plugin disable/shutdown).

- You **do not** need to manually call `initialize()` and `stop()` yourself in normal usage; it is handled by the main plugin through these functions.

#### What you must do in your implementation

Because these calls are automatic:

- `initialize()` must be **safe to call once during startup**:
  - Set up listeners, commands, tasks.
  - Allocate any needed resources.
  - If it throws, the core logs `"Failed to initialize plugin extension: ..."`.

- `stop()` must be **safe to call once during shutdown**:
  - Clean up all resources allocated in `initialize()`.
  - Unregister listeners, cancel tasks, close connections.
  - If it throws, the core logs `"Failed to stop plugin extension: ..."`.

- `getName()` is also used in the log message on successful initialization:
  - `"X plugin initialized."` → make sure it returns a meaningful name.

### Example implementation

```java
package my.plugin;

import fr.fuzeblocks.homeplugin.core.plugin.HomePlugin;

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
        // Called automatically by initPluginFunc()
        // Setup logic here
    }

    @Override
    public void stop() {
        // Called automatically by stopPluginFunc()
        // Cleanup logic here
    }
}
```

---

## `PluginLoader` interface

```java
package fr.fuzeblocks.homeplugin.core.plugin;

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

`PluginLoader` abstracts **plugin registration** and access to registered `HomePlugin` instances:

- `loadPlugin` – add a new extension.
- `getHomePlugin` – list all extensions currently registered.
- `unregisterPlugin` – remove a previously loaded extension.

The core uses `getHomePlugin()` when running `initPluginFunc()` and `stopPluginFunc()` to iterate over all registered `HomePlugin` implementations.

### Method details

- `void loadPlugin(HomePlugin homePlugin)`  
  Register the given plugin with the loader.

- `List<HomePlugin> getHomePlugin()`  
  Returns the list of registered `HomePlugin` instances.  
  This list is the source for the lifecycle loops shown above.

- `void unregisterPlugin(HomePlugin homePlugin)`  
  Remove the plugin from the loader; after this, it will no longer be iterated over by `initPluginFunc` / `stopPluginFunc`.

---

## `PluginManager` class

```java
package fr.fuzeblocks.homeplugin.core.plugin;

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

`PluginManager` is the standard **singleton implementation** of `PluginLoader`. It maintains a global in‑memory list of all registered `HomePlugin` instances.

It is the object used by the main plugin in your `initPluginFunc()` and `stopPluginFunc()` loops via `pluginManager.getHomePlugin()`.

### Behavior

- `getInstance()`  
  Returns the global `PluginManager` instance (created lazily).

- `loadPlugin(HomePlugin homePlugin)`  
  Adds the extension instance to the global list.  
  Once loaded, it is eligible for automatic `initialize()` and `stop()` calls, because `initPluginFunc` and `stopPluginFunc` will iterate over this list.

- `getHomePlugin()`  
  Returns the underlying `List<HomePlugin>` of currently registered extensions.

- `unregisterPlugin(HomePlugin homePlugin)`  
  Removes the given instance from the list, so it will no longer be processed by the lifecycle loops.

> Note: This implementation is not synchronized and returns the actual list object; concurrent modifications or direct list editing must be handled with care.

---

## Lifecycle: how everything fits together

Putting it all together:

1. **Your extension implements `HomePlugin`.**
2. **Some registration code** (for example in the main plugin) does:
   ```java
   PluginManager pluginManager = PluginManager.getInstance();
   pluginManager.loadPlugin(new MyHomePlugin());
   ```
   The instance is now stored in `homePlugins`.

3. On plugin **startup**, the core calls `initPluginFunc()`:
   ```java
   private void initPluginFunc() {
       for (HomePlugin plug : pluginManager.getHomePlugin()) {
           if (plug != null) {
               try {
                   plug.initialize();
                   getLogger().info(plug.getName() + " plugin initialized.");
               } catch (Exception e) {
                   getLogger().warning("Failed to initialize plugin extension: " + e.getMessage());
               }
           }
       }
   }
   ```
   - Every registered `HomePlugin` gets its `initialize()` method called automatically.
   - A message is logged when initialization succeeds.
   - Exceptions are caught and logged as warnings.

4. On plugin **shutdown**, the core calls `stopPluginFunc()`:
   ```java
   private void stopPluginFunc() {
       for (HomePlugin plug : pluginManager.getHomePlugin()) {
           if (plug != null) {
               try {
                   plug.stop();
               } catch (Exception e) {
                   getLogger().warning("Failed to stop plugin extension: " + e.getMessage());
               }
           }
       }
   }
   ```
   - Every registered `HomePlugin` gets its `stop()` method called automatically.
   - Exceptions during shutdown are caught and logged.

So the **effective contract** is:

- Implement `HomePlugin`.
- Register instances via `PluginManager.loadPlugin`.
- The core will:
  - Call `initialize()` on all registered plugins at startup.
  - Call `stop()` on all registered plugins at shutdown.
  - Log initialization success and any exceptions that occur.

You only need to focus on correct implementation of `initialize()` and `stop()`; the calling is handled automatically by the main plugin code.