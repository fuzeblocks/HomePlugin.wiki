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
