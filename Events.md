Here is a list with the existing event :



# OnHomeCreate Event

**Description:**  
The `OnHomeCreate` event is triggered when a player creates a home.

**Constructors:**  
- `OnHomeCreate(Player player, Location location, int type, String homeName)`

**Methods:**
- `getHomeName()`: Returns the name of the home being created.
- `setHomeName(String homeName)`: Sets the name of the home.
- `getType()`: See HomePage
- `isCancelled()`: Checks if the event is cancelled.
- `setCancelled(boolean b)`: Sets the event as cancelled or not.
- `getPlayer()`: Returns the player who created the home.
- `getLocation()`: Returns the location of the home.
- `setLocation(Location location)`: Sets the location of the home.

**Example Usage:**
```java
// Example of using the OnHomeCreate event
@EventHandler
public void onHomeCreate(OnHomeCreate event) {
    Player player = event.getPlayer();
    String homeName = event.getHomeName();
    Location location = event.getLocation();
    
    // Your logic here
}
```



# OnHomeDelete Event

**Description:**  
The `OnHomeDelete` event is triggered when a player deletes a home.

**Constructors:**  
- `OnHomeDelete(Player player, Location location, int type, String homeName)`

**Methods:**
- `getHomeName()`: Returns the name of the home being deleted.
- `getType()`: See HomePage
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
    SyncMethod type = event.getType();
    
    if (type == SyncMethod.MYSQL) {
        // logic
    } else {
        // logic
    }
}
```
