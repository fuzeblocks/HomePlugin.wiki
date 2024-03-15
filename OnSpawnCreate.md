# OnSpawnCreate Event

**Description:**  
The `OnSpawnCreate` event is triggered when a player creates a spawn point.

**Constructors:**  
- `OnSpawnCreate(Player player, Location location, int type)`: Constructs a new `OnSpawnCreate` event.

**Methods:**
- `getPlayer()`: Returns the player who created the spawn point.
- `getLocation()`: Returns the location of the spawn point.
- `setLocation(Location location)`: Sets the location of the spawn point.
- `getType()`: Returns the type of the spawn creation. Returns `1` if the creation is successful.
- `isCancelled()`: Checks if the event is cancelled.
- `setCancelled(boolean cancelled)`: Sets the event as cancelled or not.

**Example Usage:**
```java
// Example of using the OnSpawnCreate event
@EventHandler
public void onSpawnCreate(OnSpawnCreate event) {
    Player player = event.getPlayer();
    Location location = event.getLocation();
    int type = event.getType();
    
    if (type == 1) {
        // Spawn creation logic
    } else {
        // Handling spawn creation failure
    }
}
