# OnHomeTeleport Event

**Description:**  
The `OnHomeTeleport` event is triggered when a player teleports to their home.

**Constructors:**  
- `OnHomeTeleport(Player player, Location homeLocation)`: Constructs a new `OnHomeTeleport` event.

**Methods:**
- `getPlayer()`: Returns the player who teleported.
- `setPlayer(Player player)`: Sets the player who teleported.
- `getHomeLocation()`: Returns the location of the home the player teleported to.
- `setHomeLocation(Location homeLocation)`: Sets the location of the home the player teleported to.
- `isCancelled()`: Checks if the event is cancelled.
- `setCancelled(boolean cancelled)`: Sets the event as cancelled or not.

**Example Usage:**
```java
// Example of using the OnHomeTeleport event
@EventHandler
public void onHomeTeleport(OnHomeTeleport event) {
    Player player = event.getPlayer();
    Location homeLocation = event.getHomeLocation();
    
    // Your logic here
}
