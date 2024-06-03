# GitHub Wiki for fr.fuzeblocks.homeplugin.spawn

## YAML SpawnManager

### Overview

The `fr.fuzeblocks.homeplugin.spawn.yml.SpawnManager` class manages the spawn locations in a YAML file. It provides methods to set, get, check, and remove spawn locations for different worlds.

### Class: SpawnManager

#### Package
```java
package fr.fuzeblocks.homeplugin.spawn.yml;
```

#### Imports
```java
import fr.fuzeblocks.homeplugin.status.StatusManager;
import org.bukkit.Bukkit;
import org.bukkit.Location;
import org.bukkit.World;
import org.bukkit.configuration.file.YamlConfiguration;
import org.bukkit.entity.Player;

import java.io.File;
import java.io.IOException;
import java.util.Objects;
```

#### Fields

- `private final YamlConfiguration yaml;`
- `private final File file;`

#### Constructor
```java
public SpawnManager(File file) {
    this.file = file;
    yaml = YamlConfiguration.loadConfiguration(file);
}
```

#### Methods

- `public boolean setSpawn(Location location)`
    - Sets the spawn location in the YAML file for a specific world.
    - Parameters: `Location location`
    - Returns: `boolean`

- `public Location getSpawn(World world)`
    - Retrieves the spawn location from the YAML file for a specific world.
    - Parameters: `World world`
    - Returns: `Location`

- `public boolean hasSpawn(World world)`
    - Checks if a spawn location exists in the YAML file for a specific world.
    - Parameters: `World world`
    - Returns: `boolean`

- `public boolean removeSpawn(World world)`
    - Removes the spawn location from the YAML file for a specific world.
    - Parameters: `World world`
    - Returns: `boolean`

- `public boolean isStatus(Player player)`
    - Checks the status of a player using the `StatusManager`.
    - Parameters: `Player player`
    - Returns: `boolean`

### Usage Example
```java
File file = new File("spawns.yml");
SpawnManager spawnManager = new SpawnManager(file);

// Set a spawn location
spawnManager.setSpawn(new Location(world, x, y, z, yaw, pitch));

// Get a spawn location
Location spawnLocation = spawnManager.getSpawn(world);

// Check if a spawn location exists
boolean exists = spawnManager.hasSpawn(world);

// Remove a spawn location
spawnManager.removeSpawn(world);

// Check player status
boolean status = spawnManager.isStatus(player);
```


## MySQL SpawnManager

### Overview

The `fr.fuzeblocks.homeplugin.spawn.sql.SpawnManager` class manages the spawn locations in a MySQL database. It provides methods to set, get, check, and remove spawn locations for different worlds.

### Class: SpawnManager

#### Package
```java
package fr.fuzeblocks.homeplugin.spawn.sql;
```

#### Fields

- `private final Connection connection = DatabaseConnection.getConnection();`

#### Methods

- `public boolean setSpawn(Location location)`
    - Sets the spawn location in the MySQL database for a specific world.
    - Parameters: `Location location`
    - Returns: `boolean`

- `public Location getSpawn(World world)`
    - Retrieves the spawn location from the MySQL database for a specific world.
    - Parameters: `World world`
    - Returns: `Location`

- `public boolean hasSpawn(World world)`
    - Checks if a spawn location exists in the MySQL database for a specific world.
    - Parameters: `World world`
    - Returns: `boolean`

- `public boolean removeSpawn(World world)`
    - Removes the spawn location from the MySQL database for a specific world.
    - Parameters: `World world`
    - Returns: `boolean`

- `public boolean isStatus(Player player)`
    - Checks the status of a player using the `StatusManager`.
    - Parameters: `Player player`
    - Returns: `boolean`

### Usage Example
```java
SpawnManager spawnManager = new SpawnManager();

// Set a spawn location
spawnManager.setSpawn(new Location(world, x, y, z, yaw, pitch));

// Get a spawn location
Location spawnLocation = spawnManager.getSpawn(world);

// Check if a spawn location exists
boolean exists = spawnManager.hasSpawn(world);

// Remove a spawn location
spawnManager.removeSpawn(world);

// Check player status
boolean status = spawnManager.isStatus(player);
```