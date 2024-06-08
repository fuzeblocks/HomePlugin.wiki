# Documentation for the Plugin System `fr.fuzeblocks.homeplugin.plugin`

## Introduction

This plugin system allows for creating extensible plugins for a Java application. It includes interfaces for defining plugins and loading them, as well as a plugin manager class to manage them.

## Interfaces and Classes

### HomePlugin

The `HomePlugin` interface defines the necessary methods that each plugin must implement.

```java
package fr.fuzeblocks.homeplugin.plugin;

public interface HomePlugin {
    String getName();
    String getVersion();
    String getAuthor();
    String[] getAuthors();

    /**
     * Initialize the plugin.
     *
     * @return true if initialization is successful, false otherwise
     */
    boolean initialize();

    /**
     * Stop the plugin and perform any necessary cleanup.
     *
     * @return true if the plugin was successfully stopped, false otherwise
     */
    boolean stop();
}
```

### PluginLoader

The `PluginLoader` interface defines methods for loading, retrieving, and unregistering plugins.

```java
package fr.fuzeblocks.homeplugin.plugin;

import java.util.List;

public interface PluginLoader {
    void loadPlugin(HomePlugin homePlugin);
    List<HomePlugin> getHomePlugin();
    void unregisterPlugin(HomePlugin homePlugin);
}
```

### PluginManager

The `PluginManager` class implements `PluginLoader` and manages loaded plugins.

```java
package fr.fuzeblocks.homeplugin.plugin;

import java.util.ArrayList;
import java.util.List;

public class PluginManager implements PluginLoader {
    private static PluginManager pluginManager = null;
    private static List<fr.fuzeblocks.homeplugin.plugin.HomePlugin> homePlugins = new ArrayList<>();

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

    public static PluginManager getInstance() {
        if (pluginManager == null) {
            pluginManager = new PluginManager();
        }
        return pluginManager;
    }
}
```

## Creating a Plugin

To create a plugin, you need to implement the `HomePlugin` interface. Here is a simple example:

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
        // Initialization logic here
        System.out.println("Example Plugin initialized");
        return true;
    }

    @Override
    public boolean stop() {
        // Cleanup logic here
        System.out.println("Example Plugin stopped");
        return true;
    }
}
```

## Loading and Managing Plugins

To load and manage plugins, you use the `PluginManager` class. Here is how to do it:

```java
import fr.fuzeblocks.homeplugin.plugin.PluginManager;
import com.example.plugins.ExamplePlugin;

public class Main {
    public static void main(String[] args) {
        PluginManager pluginManager = PluginManager.getInstance();

        // Create a new instance of the plugin
        ExamplePlugin examplePlugin = new ExamplePlugin();

        // Load the plugin
        pluginManager.loadPlugin(examplePlugin);

        // Initialize the plugin
        examplePlugin.initialize();

        // List all loaded plugins
        for (HomePlugin plugin : pluginManager.getHomePlugin()) {
            System.out.println("Loaded plugin: " + plugin.getName());
        }

        // Unregister the plugin
        pluginManager.unregisterPlugin(examplePlugin);

        // Stop the plugin
        examplePlugin.stop();
    }
}
```

## Conclusion

This guide has shown you how to create and use plugins with the `fr.fuzeblocks.homeplugin.plugin` system. By following these steps, you can develop modular and extensible plugins for your Java application.