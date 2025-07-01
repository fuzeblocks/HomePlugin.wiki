# Documentation for fr.fuzeblocks.homeplugin.home.*

The HomePlugin API provides functionality for managing player homes in a Minecraft server. The plugin supports two storage mechanisms: YAML and MySQL. Each storage mechanism uses a different `HomeManager` class.

## Classes

### YAML HomeManager

For YAML storage, use the `HomeYMLManager` class in the package `fr.fuzeblocks.homeplugin.home.yml`.

#### Class: HomeYMLManager

##### Constructor
```java
public HomeYMLManager(File file)
```

##### Methods

- `boolean addHome(Player player, String name)`
    - Adds a home location for the specified player.
    - **Parameters:**
        - `Player player`: The player for whom the home is being added.
        - `String name`: The name of the home.
    - **Returns:** `true` if the home was added successfully, `false` if a home with the same name already exists.

- `List<Location> getHomesLocation(Player player)`
    - Retrieves all home locations for the specified player.
    - **Parameters:**
        - `Player player`: The player whose homes are being retrieved.
    - **Returns:** A list of `Location` objects representing the player's homes.

- `int getHomeNumber(Player player)`
    - Retrieves the number of homes for the specified player.
    - **Parameters:**
        - `Player player`: The player whose number of homes is being retrieved.
    - **Returns:** The number of homes the player has.

- `List<String> getHomesName(Player player)`
    - Retrieves the names of all homes for the specified player.
    - **Parameters:**
        - `Player player`: The player whose home names are being retrieved.
    - **Returns:** A list of home names.

- `CacheManager getCacheManager()`
    - Retrieves the cache manager instance.
    - **Returns:** The `CacheManager` instance.

- `Location getHomeLocation(Player player, String homeName)`
    - Retrieves the location of a specific home for the specified player.
    - **Parameters:**
        - `Player player`: The player whose home location is being retrieved.
        - `String homeName`: The name of the home.
    - **Returns:** The `Location` of the home, or `null` if the home does not exist.

- `boolean deleteHome(Player player, String homeName)`
    - Deletes a specific home for the specified player.
    - **Parameters:**
        - `Player player`: The player whose home is being deleted.
        - `String homeName`: The name of the home to delete.
    - **Returns:** `true` if the home was deleted successfully, `false` otherwise.

- `boolean isStatus(Player player)`
    - Checks the status of the specified player.
    - **Parameters:**
        - `Player player`: The player whose status is being checked.
    - **Returns:** The status of the player.

- `boolean exist(Player player, String homeName)`
    - Checks if a specific home exists for the specified player.
    - **Parameters:**
        - `Player player`: The player whose home existence is being checked.
        - `String homeName`: The name of the home.
    - **Returns:** `true` if the home exists, `false` otherwise.

#### YAML Example
```java
File file = new File("path/to/yaml/file");
HomeYMLManager homeManager = new HomeYMLManager(file); //Or use HomePlugin.getHomeYMLManager();

// Add a home
boolean success = homeManager.addHome(player, "homeName");

// Get home locations
List<Location> locations = homeManager.getHomesLocation(player);

// Get the number of homes
int numberOfHomes = homeManager.getHomeNumber(player);

// Get the names of homes
List<String> homeNames = homeManager.getHomesName(player);

// Delete a home
boolean deleted = homeManager.deleteHome(player, "homeName");

// Check if a home exists
boolean exists = homeManager.exist(player, "homeName");
```

---

### MySQL HomeManager

For MySQL storage, use the `HomeSQLManager` class in the package `fr.fuzeblocks.homeplugin.home.sql`.

#### Class: HomeSQLManager

##### Methods

- `boolean addHome(Player player, String name)`
    - Adds a home location for the specified player.
    - **Parameters:**
        - `Player player`: The player for whom the home is being added.
        - `String name`: The name of the home.
    - **Returns:** `true` if the home was added successfully, `false` otherwise.

- `List<Location> getHomesLocation(Player player)`
    - Retrieves all home locations for the specified player.
    - **Parameters:**
        - `Player player`: The player whose homes are being retrieved.
    - **Returns:** A list of `Location` objects representing the player's homes.

- `int getHomeNumber(Player player)`
    - Retrieves the number of homes for the specified player.
    - **Parameters:**
        - `Player player`: The player whose number of homes is being retrieved.
    - **Returns:** The number of homes the player has.

- `List<String> getHomesName(Player player)`
    - Retrieves the names of all homes for the specified player.
    - **Parameters:**
        - `Player player`: The player whose home names are being retrieved.
    - **Returns:** A list of home names.

- `CacheManager getCacheManager()`
    - Retrieves the cache manager instance.
    - **Returns:** The `CacheManager` instance.

- `Location getHomeLocation(Player player, String homeName)`
    - Retrieves the location of a specific home for the specified player.
    - **Parameters:**
        - `Player player`: The player whose home location is being retrieved.
        - `String homeName`: The name of the home.
    - **Returns:** The `Location` of the home, or `null` if the home does not exist.

- `boolean deleteHome(Player player, String homeName)`
    - Deletes a specific home for the specified player.
    - **Parameters:**
        - `Player player`: The player whose home is being deleted.
        - `String homeName`: The name of the home to delete.
    - **Returns:** `true` if the home was deleted successfully, `false` otherwise.

- `boolean isStatus(Player player)`
    - Checks the status of the specified player.
    - **Parameters:**
        - `Player player`: The player whose status is being checked.
    - **Returns:** The status of the player.

- `boolean exist(Player player, String homeName)`
    - Checks if a specific home exists for the specified player.
    - **Parameters:**
        - `Player player`: The player whose home existence is being checked.
        - `String homeName`: The name of the home.
    - **Returns:** `true` if the home exists, `false` otherwise.

#### MySQL Example
```java
HomeSQLManager homeManager = HomePlugin.getHomeSQLManager();

// Add a home
boolean success = homeManager.addHome(player, "homeName");

// Get home locations
List<Location> locations = homeManager.getHomesLocation(player);

// Get the number of homes
int numberOfHomes = homeManager.getHomeNumber(player);

// Get the names of homes
List<String> homeNames = homeManager.getHomesName(player);

// Delete a home
boolean deleted = homeManager.deleteHome(player, "homeName");

// Check if a home exists
boolean exists = homeManager.exist(player, "homeName");
```