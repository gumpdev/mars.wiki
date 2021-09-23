### Events:

Need declare ```Intent.INTERACTIONS``` to Work

- [onMobInteract](#onMobInteract) 
- [onItemInteract](#onItemInteract)
- [onBlockInteract](#onBlockInteract)

<br>
<a id="onMobInteract"></a>

#### ```Mars.interactions.onMobInteract(Entity entity, MobInteract action)``` -> void

  - ```entity``` is the entity will be listened
  - ```action``` is an action with [PlayerInteractAtEntityEvent](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/event/player/PlayerInteractAtEntityEvent.html)

Will listen when any player interacts with this entity

<br>
<a id="onItemInteract"></a>

#### ```Mars.interactions.onItemInteract(ItemStack item, ItemInteract action)``` -> void

  - ```item``` is the entity will be listened
  - ```action``` is an action with [PlayerInteractEvent](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/player/PlayerInteractEvent.html)

Will listen when any player interacts with the item

<br>
<a id="onBlockInteract"></a>

#### ```Mars.interactions.onBlockInteract(Material materiakl, ItemInteract action)``` -> void

  - ```item``` is the material of block will be listened
  - ```action``` is an action with [PlayerInteractEvent](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/player/PlayerInteractEvent.html)

Will listen when any player interacts with the type of block
