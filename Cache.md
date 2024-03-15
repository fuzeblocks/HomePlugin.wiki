# CacheManager

The `CacheManager` class is responsible for managing a cache of player homes in the HomePlugin.

## Constructors
- `CacheManager()`: Constructs a new CacheManager instance.

## Methods
- `addHomeInCache(Player player, String homeName, Location location)`: Adds a home to the cache for the specified player.
- `getHomesInCache(Player player)`: Retrieves the homes cached for the specified player.
- `delHomeInCache(Player player, String homeName)`: Removes a home from the cache for the specified player.
- `clear()`: Clears the entire cache.
- `clearPlayer(Player player)`: Clears the cache for the specified player.
- `addAllPlayerHomes(Player player)`: Adds all homes of the specified player to the cache.

## Fields
- `playerHomes`: A HashMap storing player homes.

### Example Usage:
```java
CacheManager cacheManager = new CacheManager();

// Adding a home to cache
Player player = Bukkit.getPlayer("examplePlayer");
Location homeLocation = new Location(world, x, y, z);
cacheManager.addHomeInCache(player, "home1", homeLocation);

// Getting homes from cache
HashMap<String, Location> homes = cacheManager.getHomesInCache(player);

// Removing a home from cache
cacheManager.delHomeInCache(player, "home1");

// Clearing cache
cacheManager.clear();

// Clearing cache for a specific player
cacheManager.clearPlayer(player);

// Adding all player homes to cache
cacheManager.addAllPlayerHomes(player);
