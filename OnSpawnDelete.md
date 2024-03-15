# OnSpawnDelete Event

**Description:**  
The `OnSpawnDelete` event is triggered when a player deletes a spawn point.

**Constructors:**  
- `OnSpawnDelete(Player player, Location location, int type)`: Constructs a new `OnSpawnDelete` event.

**Methods:**
- `getPlayer()`: Returns the player who deleted the spawn point.
- `getLocation()`: Returns the location of the spawn point.
- `setLocation(Location location)`: Sets the location of the spawn point.
- `getType()`: Returns the type of the spawn deletion. Returns `1` if the deletion is successful.
- `isCancelled()`: Checks if the event is cancelled.
- `setCancelled(boolean cancelled)`: Sets the event as cancelled or not.

**Example Usage:**
```java
// Example of using the OnSpawnDelete event
@EventHandler
public void onSpawnDelete(OnSpawnDelete event) {
    Player player = event.getPlayer();
    Location location = event.getLocation();
    int type = event.getType();
    
    if (type == 1) {
        // Spawn deletion logic
    } else {
        // Handling spawn deletion failure
    }
}
