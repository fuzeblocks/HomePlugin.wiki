# OnHomeDelete Event

**Description:**  
The `OnHomeDelete` event is triggered when a player deletes a home.

**Constructors:**  
- `OnHomeDelete(Player player, Location location, int type, String homeName)`

**Methods:**
- `getHomeName()`: Returns the name of the home being deleted.
- `getType()`: Returns the type of the deletion. Returns `1` if the deletion is successful.
- `isCancelled()`: Checks if the event is cancelled.
- `setCancelled(boolean b)`: Sets the event as cancelled or not.
- `getPlayer()`: Returns the player who deleted the home.
- `getLocation()`: Returns the location of the home.

**Example Usage:**
```java
// Example of using the OnHomeDelete event
@EventHandler
public void onHomeDelete(OnHomeDelete event) {
    Player player = event.getPlayer();
    String homeName = event.getHomeName();
    Location location = event.getLocation();
    int type = event.getType();
    
    if (type == 1) {
        // logic
    } else {
        // logic
    }
}
