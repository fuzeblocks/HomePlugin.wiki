# HomePlugin API Documentation

## Package: fr.fuzeblocks.homeplugin.api.event

This package contains events related to the HomePlugin.

### OnHomeCreate Event

#### Description
The `OnHomeCreate` event is triggered when a player creates a home.

#### Constructors
- `OnHomeCreate(Player player, Location location, int type, String homeName)`

#### Methods

##### `getHomeName()`
- Returns the name of the home being created.

##### `setHomeName(String homeName)`
- Sets the name of the home.

##### `getType()`
- Returns the type of the home.

##### `isCancelled()`
- Checks if the event is cancelled.

##### `setCancelled(boolean b)`
- Sets the event as cancelled or not.

##### `getPlayer()`
- Returns the player who created the home.

##### `getLocation()`
- Returns the location of the home.

##### `setLocation(Location location)`
- Sets the location of the home.

#### Example Usage
```java
// Example of using the OnHomeCreate event
@EventHandler
public void onHomeCreate(OnHomeCreate event) {
    Player player = event.getPlayer();
    String homeName = event.getHomeName();
    Location location = event.getLocation();
    
    // Your logic here
}
