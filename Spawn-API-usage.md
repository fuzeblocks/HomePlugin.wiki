# Documentation for fr.fuzeblocks.homeplugin.spawn

## YAML SpawnManager

### Overview

The `fr.fuzeblocks.homeplugin.spawn.yml.SpawnYMLManager` class manages the spawn locations in a YAML file. It provides methods to set, get, check, and remove spawn locations for different worlds.

### Class: SpawnYMLManager

#### Package
```java
package fr.fuzeblocks.homeplugin.spawn.yml;
```

#### Constructor
```java
public SpawnYMLManager(File file) {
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
SpawnYMLManager spawnManager = new SpawnYMLManager(file); //Or use HomePlugin.getSpawnYMLManager();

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

The `fr.fuzeblocks.homeplugin.spawn.sql.SpawnSQLManager` class manages the spawn locations in a MySQL database. It provides methods to set, get, check, and remove spawn locations for different worlds.

### Class: SpawnSQLManager

#### Package
```java
package fr.fuzeblocks.homeplugin.spawn.sql;
```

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
SpawnSQLManager spawnManager = HomePlugin.getSpawnSQLManager();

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