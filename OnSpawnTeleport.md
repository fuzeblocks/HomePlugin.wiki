# OnSpawnTeleport Event

**Description:**  
The `OnSpawnTeleport` event is triggered when a player teleports to a spawn point.

**Constructors:**  
- `OnSpawnTeleport(Player player, Location spawnLocation)`: Constructs a new `OnSpawnTeleport` event.

**Methods:**
- `getPlayer()`: Returns the player who teleported to the spawn point.
- `setPlayer(Player player)`: Sets the player who teleported to the spawn point.
- `getSpawnLocation()`: Returns the location of the spawn point.
- `setSpawnLocation(Location spawnLocation)`: Sets the location of the spawn point.
- `isCancelled()`: Checks if the event is cancelled.
- `setCancelled(boolean cancelled)`: Sets the event as cancelled or not.

**Example Usage:**
```java
// Example of using the OnSpawnTeleport event
@EventHandler
public void onSpawnTeleport(OnSpawnTeleport event) {
    Player player = event.getPlayer();
    Location spawnLocation = event.getSpawnLocation();
    
    // Your logic here
}
