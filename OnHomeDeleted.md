# OnHomeDelete Event

The `OnHomeDelete` event is triggered when a player's home is deleted.

## Extends
`org.bukkit.event.Event`, `org.bukkit.event.Cancellable`

## Constructors
- `OnHomeDelete(Player player, Location location, int type, String homeName)`: Constructs a new `OnHomeDelete` event.

## Methods
- `getPlayer()`: Retrieves the player associated with this event.
- `getLocation()`: Retrieves the location of the home that was deleted.
- `getType()`: Retrieves the type of deletion. Returns `1` if the deletion is successful.
- `getHomeName()`: Retrieves the name of the home that was deleted.
- `isCancelled()`: Checks if this event is cancelled.
- `setCancelled(boolean)`: Sets whether this event should be cancelled.

## Fields
- `handlers`: A list of event handlers.

## Example
```java
public void deleteHome(Player player, Location location, String homeName) {
    // Some deletion logic
    OnHomeDelete event = new OnHomeDelete(player, location, 1, homeName);
    Bukkit.getPluginManager().callEvent(event);
    if (!event.isCancelled()) {
        // Perform deletion
    }
}
