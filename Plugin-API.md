# 🔌 Plugin System – `fr.fuzeblocks.homeplugin.plugin`

This document describes the lightweight plugin extension framework embedded in **HomePlugin**.  
It allows you (or third‑party developers) to register modular components that follow a simple lifecycle (`initialize` → runtime → `stop`).

---

## 🧩 Overview

Core elements:

| Element | Type | Purpose |
|---------|------|---------|
| `HomePlugin` | Interface | Contract every extension must implement. |
| `PluginLoader` | Interface | Abstraction for loading / listing / unregistering plugins. |
| `PluginManager` | Class (singleton) | Default in-memory implementation managing registered plugins. |

The system is intentionally minimal: no classloader isolation, no automatic discovery, no dependency graph.  
You control instantiation and registration explicitly in code.

---

## 📦 Package

```
fr.fuzeblocks.homeplugin.plugin
```

---

## 🧪 Interface: `HomePlugin`

```java
package fr.fuzeblocks.homeplugin.plugin;

public interface HomePlugin {
    String getName();
    String getVersion();
    String getAuthor();
    String[] getAuthors();

    /**
     * Called when the HomePlugin is enabled.
     * @return true if initialization succeeded, false otherwise
     */
    boolean initialize();

    /**
     * Called when the HomePlugin is disabled.
     * @return true if cleanup succeeded, false otherwise
     */
    boolean stop();
}
```

### Responsibilities

| Method | Description |
|--------|-------------|
| `getName()` | Human-readable name (display / logging). |
| `getVersion()` | Semantic/version string. |
| `getAuthor()` | Primary author (legacy convenience). |
| `getAuthors()` | Full list of contributors. |
| `initialize()` | Allocate resources, register listeners/commands, return success. |
| `stop()` | Release resources, save state, unregister hooks. |

---

## 🧱 Interface: `PluginLoader`

```java
public interface PluginLoader {
    void loadPlugin(HomePlugin homePlugin);
    List<HomePlugin> getHomePlugin();
    void unregisterPlugin(HomePlugin homePlugin);
}
```

| Method | Contract |
|--------|----------|
| `loadPlugin(plugin)` | Adds a plugin to the runtime set (does NOT implicitly call `initialize()`). |
| `getHomePlugin()` | Returns current loaded collection (mutable list reference in current implementation). |
| `unregisterPlugin(plugin)` | Removes a plugin (does NOT implicitly call `stop()`). |

> You are responsible for invoking lifecycle methods around these operations.

---

## ⚙️ Class: `PluginManager` (Singleton)

```java
public class PluginManager implements PluginLoader {
    private static PluginManager pluginManager = null;
    private static List<HomePlugin> homePlugins = new ArrayList<>();

    @Override
    public void loadPlugin(HomePlugin homePlugin) {
        homePlugins.add(homePlugin);
    }

    @Override
    public List<HomePlugin> getHomePlugin() {
        return homePlugins;
    }

    @Override
    public void unregisterPlugin(HomePlugin homePlugin) {
        homePlugins.remove(homePlugin);
    }

    public static PluginManager getInstance() {
        if (pluginManager == null) {
            pluginManager = new PluginManager();
        }
        return pluginManager;
    }
}
```

### Characteristics

| Aspect | Notes |
|--------|-------|
| Storage | Static `List<HomePlugin>` (shared across calls). |
| Singleton | Lazy-instantiated; no thread-safety guard. |
| Lifecycle coupling | Not automatic—explicit calls required. |
| Concurrency | NOT thread-safe; external synchronization required if accessed from multiple threads. |
| Duplicate handling | No prevention of loading two plugins with same name/version. You must check manually. |

---

## 🛠 Implementing a Plugin

```java
package com.example.plugins;

import fr.fuzeblocks.homeplugin.plugin.HomePlugin;

public class ExamplePlugin implements HomePlugin {

    @Override
    public String getName() {
        return "Example Plugin";
    }

    @Override
    public String getVersion() {
        return "1.0.0";
    }

    @Override
    public String getAuthor() {
        return "John Doe";
    }

    @Override
    public String[] getAuthors() {
        return new String[]{"John Doe", "Jane Smith"};
    }

    @Override
    public boolean initialize() {
        // Startup logic: register commands, event listeners, caches, etc.
        System.out.println("[ExamplePlugin] Initialized");
        return true;
    }

    @Override
    public boolean stop() {
        // Cleanup logic: flush data, unregister listeners, close resources
        System.out.println("[ExamplePlugin] Stopped");
        return true;
    }
}
```

---

## 🚀 Loading & Managing Plugins

Minimal bootstrap:

```java
import fr.fuzeblocks.homeplugin.plugin.PluginManager;
import fr.fuzeblocks.homeplugin.plugin.HomePlugin;
import com.example.plugins.ExamplePlugin;

public class Main {
    public static void main(String[] args) {
        PluginManager pluginManager = PluginManager.getInstance();

        ExamplePlugin example = new ExamplePlugin();

        // Register
        pluginManager.loadPlugin(example);

        // Initialize explicitly
        if (!example.initialize()) {
            System.err.println("Failed to initialize plugin: " + example.getName());
        }

        // List loaded plugins
        for (HomePlugin p : pluginManager.getHomePlugin()) {
            System.out.printf("Loaded: %s v%s by %s%n", p.getName(), p.getVersion(), p.getAuthor());
        }

        // Shutdown cycle
        example.stop();
        pluginManager.unregisterPlugin(example);
    }
}
```

---

## 🔄 Recommended Lifecycle Pattern

| Phase | Action |
|-------|--------|
| Pre-Load | Instantiate plugin objects (dependency inject if needed). |
| Load | `pluginManager.loadPlugin(plugin)` |
| Initialize | `plugin.initialize()` and verify `true`. |
| Runtime | Use plugin features (commands, hooks). |
| Shutdown | `plugin.stop()` then `pluginManager.unregisterPlugin(plugin)` |

You may wrap this in a helper:

```java
public boolean registerAndInit(HomePlugin plugin) {
    PluginManager pm = PluginManager.getInstance();
    pm.loadPlugin(plugin);
    if (!plugin.initialize()) {
        pm.unregisterPlugin(plugin);
        return false;
    }
    return true;
}
```

---

## 🛡️ Error Handling Suggestions

| Scenario | Mitigation |
|----------|------------|
| Initialization fails | Return `false` from `initialize()`; log reason; unregister plugin. |
| Duplicate plugin name | Maintain a registry map `name → plugin`; reject duplicates. |
| Concurrent registration | Wrap manager access with synchronization or use `CopyOnWriteArrayList`. |
| Stop failure | Return `false`; optionally attempt fallback cleanup, warn operator. |

---

## 🧪 Adding Safety (Optional Enhancements)

You can extend `PluginManager` in your own fork:

```java
public synchronized void loadPlugin(HomePlugin plugin) {
    if (getHomePlugin().stream().anyMatch(p -> p.getName().equalsIgnoreCase(plugin.getName()))) {
        throw new IllegalStateException("Plugin name already registered: " + plugin.getName());
    }
    PluginManager.homePlugins.add(plugin);
}
```

---

## ✅ Best Practices

| Practice | Benefit |
|----------|---------|
| Keep `initialize()` fast | Avoid blocking main server thread (if invoked on it). |
| Fail fast on missing dependencies | Prevent half-initialized state. |
| Log version + authors on init | Helps debugging deployments. |
| Always call `stop()` before unregistering | Resource hygiene (DB handles, threads). |
| Avoid static state inside plugins unless necessary | Reduces memory leaks & reload issues. |
| Provide an internal health check method (optional) | Monitoring & diagnostics. |

---

## 🔍 Debugging Checklist

| Symptom | Check |
|---------|-------|
| Plugin not appearing in list | Was `loadPlugin()` called? |
| Features inactive | Did `initialize()` return `true`? |
| Memory leak on shutdown | Confirm `stop()` releases references & tasks. |
| Duplicate behavior | Multiple instances loaded? Add duplicate guard. |
| Random concurrency bugs | Access from async threads? Add synchronization. |

---

## 🧬 Extending the System (Ideas)

| Feature | Approach |
|---------|----------|
| Dependency ordering | Add `getDependencies()` to `HomePlugin` and topologically sort. |
| Event bus | Inject shared event dispatcher into each plugin on init. |
| Config auto-binding | Provide a configuration service accessible during `initialize()`. |
| Hot reloading | Track classloaders per plugin; unload via custom URLClassLoader (advanced). |
| Metrics | Wrap lifecycle calls and publish timings. |

---

## 🧾 Example: Bulk Initialization

```java
List<HomePlugin> plugins = List.of(new ExamplePlugin(), new AnotherPlugin());
PluginManager pm = PluginManager.getInstance();

for (HomePlugin plugin : plugins) {
    pm.loadPlugin(plugin);
    if (!plugin.initialize()) {
        System.err.println("Failed to init: " + plugin.getName());
        pm.unregisterPlugin(plugin);
    }
}

// ... later
for (HomePlugin plugin : new ArrayList<>(pm.getHomePlugin())) {
    if (!plugin.stop()) {
        System.err.println("Failed to stop: " + plugin.getName());
    }
    pm.unregisterPlugin(plugin);
}
```

---

## 📎 Related Components

This system is intentionally isolated. You can bridge it with:
- Internal command registration
- Event dispatch (Bukkit/other)
- Dependency injection frameworks (Guice / Spring lightweight modules)
- Configuration loaders

---

## 🧷 Summary

The plugin framework in `fr.fuzeblocks.homeplugin.plugin` is a **minimal contract**:
- Define `HomePlugin`
- Register via `PluginManager`
- Manually control lifecycle
- Extend as needed for larger ecosystems

It’s a solid foundation for structured modularization without heavy overhead.

---

If you’d like, I can prepare:
- A version with thread-safe manager
- A dependency resolution helper
- An example “plugin manifest” spec

Just ask!