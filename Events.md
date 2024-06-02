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
```


# OnSpawnCreate Event

**Description:**  
The `OnSpawnCreate` event is triggered when a player creates a spawn point.

**Constructors:**  
- `OnSpawnCreate(Player player, Location location, int type)`: Constructs a new `OnSpawnCreate` event.

**Methods:**
- `getPlayer()`: Returns the player who created the spawn point.
- `getLocation()`: Returns the location of the spawn point.
- `setLocation(Location location)`: Sets the location of the spawn point.
- `getType()`: See HomePage
- `isCancelled()`: Checks if the event is cancelled.
- `setCancelled(boolean cancelled)`: Sets the event as cancelled or not.

**Example Usage:**
```java
// Example of using the OnSpawnCreate event
@EventHandler
public void onSpawnCreate(OnSpawnCreate event) {
    Player player = event.getPlayer();
    Location location = event.getLocation();
    SyncMethod type = event.getType();
    
    if (type == SyncMethod.MYSQL) {
        // Spawn creation logic
    } else {
       
    }
}
```


# OnSpawnDelete Event

**Description:**  
The `OnSpawnDelete` event is triggered when a player deletes a spawn point.

**Constructors:**  
- `OnSpawnDelete(Player player, Location location, int type)`: Constructs a new `OnSpawnDelete` event.

**Methods:**
- `getPlayer()`: Returns the player who deleted the spawn point.
- `getLocation()`: Returns the location of the spawn point.
- `setLocation(Location location)`: Sets the location of the spawn point.
- `getType()`: See HomePage
- `isCancelled()`: Checks if the event is cancelled.
- `setCancelled(boolean cancelled)`: Sets the event as cancelled or not.

**Example Usage:**
```java
// Example of using the OnSpawnDelete event
@EventHandler
public void onSpawnDelete(OnSpawnDelete event) {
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
```


# OnTeleportTaskCanceled Event

**Description:**  
The `OnTeleportTaskCanceled` event is triggered when a teleport task is canceled.

**Constructors:**  
- `OnTeleportTaskCanceled(Player player, Location homelocation, String homeName, Task task)`: Constructs a new `OnTeleportTaskCanceled` event.

**Methods:**
- `getPlayer()`: Returns the player associated with the canceled teleport task.
- `getHomelocation()`: Returns the home location of the canceled teleport task.
- `getHomeName()`: Returns the name of the home associated with the canceled teleport task.
- `getTask()`: Returns the canceled teleport task.
- `isCancelled()`: Checks if the event is cancelled.
- `setCancelled(boolean cancelled)`: Sets the event as cancelled or not.

**Example Usage:**
```java
// Example of using the OnTeleportTaskCanceled event
@EventHandler
public void onTeleportTaskCanceled(OnTeleportTaskCanceled event) {
    Player player = event.getPlayer();
    Location homeLocation = event.getHomelocation();
    String homeName = event.getHomeName();
    Task task = event.getTask();
    
    // Your logic here
}
```