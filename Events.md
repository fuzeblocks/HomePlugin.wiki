Here is a list with the existing event :



# OnHomeCreatedEvent 

**Description:**  
The `OnHomeCreate` event is triggered when a player creates a home.

**Constructors:**  
- `OnHomeCreatedEvent(Player player, Location location, int type, String homeName)`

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
// Example of using the OnHomeCreated event
@EventHandler
public void onHomeCreatedEvent(OnHomeCreatedEvent event) {
    Player player = event.getPlayer();
    String homeName = event.getHomeName();
    Location location = event.getLocation();
    
    // Your logic here
}
```



# OnHomeDeletedEvent 

**Description:**  
The `OnHomeDeletedEvent` event is triggered when a player deletes a home.

**Constructors:**  
- `OnHomeDeletedEvent(Player player, Location location, int type, String homeName)`

**Methods:**
- `getHomeName()`: Returns the name of the home being deleted.
- `getType()`: See HomePage
- `isCancelled()`: Checks if the event is cancelled.
- `setCancelled(boolean b)`: Sets the event as cancelled or not.
- `getPlayer()`: Returns the player who deleted the home.
- `getLocation()`: Returns the location of the home.

**Example Usage:**
```java
// Example of using the OnHomeDeletedEvent
@EventHandler
public void onHomeDeletedEvent(OnHomeDeletedEvent event) {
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


# OnHomeTeleportEvent 

**Description:**  
The `OnHomeTeleportEvent` event is triggered when a player teleports to their home.

**Constructors:**  
- `OnHomeTeleportEvent(Player player, Location homeLocation)`: Constructs a new `OnHomeTeleportEvent`.

**Methods:**
- `getPlayer()`: Returns the player who teleported.
- `setPlayer(Player player)`: Sets the player who teleported.
- `getHomeLocation()`: Returns the location of the home the player teleported to.
- `setHomeLocation(Location homeLocation)`: Sets the location of the home the player teleported to.
- `isCancelled()`: Checks if the event is cancelled.
- `setCancelled(boolean cancelled)`: Sets the event as cancelled or not.

**Example Usage:**
```java
// Example of using the OnHomeTeleportEvent event
@EventHandler
public void onHomeTeleportEvent(OnHomeTeleportEvent event) {
    Player player = event.getPlayer();
    Location homeLocation = event.getHomeLocation();
    
    // Your logic here
}
```


# OnSpawnCreatedEvent

**Description:**  
The `OnSpawnCreatedEvent` event is triggered when a player creates a spawn point.

**Constructors:**  
- `OnSpawnCreatedEvent(Player player, Location location, int type)`: Constructs a new `OnSpawnCreatedEvent`.

**Methods:**
- `getPlayer()`: Returns the player who created the spawn point.
- `getLocation()`: Returns the location of the spawn point.
- `setLocation(Location location)`: Sets the location of the spawn point.
- `getType()`: See HomePage
- `isCancelled()`: Checks if the event is cancelled.
- `setCancelled(boolean cancelled)`: Sets the event as cancelled or not.

**Example Usage:**
```java
// Example of using the OnSpawnCreatedEvent 
@EventHandler
public void onSpawnCreatedEvent(OnSpawnCreatedEvent event) {
    Player player = event.getPlayer();
    Location location = event.getLocation();
    SyncMethod type = event.getType();
    
    if (type == SyncMethod.MYSQL) {
        // Spawn creation logic
    } else {
       
    }
}
```


# OnSpawnDeletedEvent

**Description:**  
The `OnSpawnDeletedEvent` event is triggered when a player deletes a spawn point.

**Constructors:**  
- `OnSpawnDeletedEvent(Player player, Location location, int type)`: Constructs a new `OnSpawnDeletedEvent`.

**Methods:**
- `getPlayer()`: Returns the player who deleted the spawn point.
- `getLocation()`: Returns the location of the spawn point.
- `setLocation(Location location)`: Sets the location of the spawn point.
- `getType()`: See HomePage
- `isCancelled()`: Checks if the event is cancelled.
- `setCancelled(boolean cancelled)`: Sets the event as cancelled or not.

**Example Usage:**
```java
// Example of using the OnSpawnDeletedEvent 
@EventHandler
public void onSpawnDeletedEvent(OnSpawnDeletedEvent event) {
    Player player = event.getPlayer();
    Location location = event.getLocation();
     SyncMethod type = event.getType();
    
    if (type == SyncMethod.MYSQL) {
        // logic
    } else {
        // logic
    }
}
```



# OnSpawnTeleportEvent

**Description:**  
The `OnSpawnTeleportEvent` event is triggered when a player teleports to a spawn point.

**Constructors:**  
- `OnSpawnTeleportEvent(Player player, Location spawnLocation)`: Constructs a new `OnSpawnTeleportEvent` event.

**Methods:**
- `getPlayer()`: Returns the player who teleported to the spawn point.
- `setPlayer(Player player)`: Sets the player who teleported to the spawn point.
- `getSpawnLocation()`: Returns the location of the spawn point.
- `setSpawnLocation(Location spawnLocation)`: Sets the location of the spawn point.
- `isCancelled()`: Checks if the event is cancelled.
- `setCancelled(boolean cancelled)`: Sets the event as cancelled or not.

**Example Usage:**
```java
// Example of using the OnSpawnTeleportEvent 
@EventHandler
public void onSpawnTeleportEvent(OnSpawnTeleportEvent event) {
    Player player = event.getPlayer();
    Location spawnLocation = event.getSpawnLocation();
    
    // Your logic here
}
```


# OnTeleportTaskCancelledEvent

**Description:**  
The `OnTeleportTaskCancelledEvent` event is triggered when a teleport task is canceled.

**Constructors:**  
- `OnTeleportTaskCanceled(Player player, Location homelocation, String homeName, Task task)`: Constructs a new `OnTeleportTaskCancelledEvent`.

**Methods:**
- `getPlayer()`: Returns the player associated with the canceled teleport task.
- `getHomelocation()`: Returns the home location of the canceled teleport task.
- `getHomeName()`: Returns the name of the home associated with the canceled teleport task.
- `getTask()`: Returns the canceled teleport task.
- `isCancelled()`: Checks if the event is cancelled.
- `setCancelled(boolean cancelled)`: Sets the event as cancelled or not.

**Example Usage:**
```java
// Example of using the OnTeleportTaskCancelledEvent
@EventHandler
public void OnTeleportTaskCancelledEvent(OnTeleportTaskCancelledEvent event) {
    Player player = event.getPlayer();
    Location homeLocation = event.getHomelocation();
    String homeName = event.getHomeName();
    Task task = event.getTask();
    
    // Your logic here
}
```