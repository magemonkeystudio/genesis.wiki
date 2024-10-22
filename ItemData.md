**ItemData should contain at least two things: material type and amount.**  
```yaml
- 'type:STONE'
- amount:10
```
**Having problems reproducing an item?**
* Simply type "/shop read" in game while holding an item. 
* The information will be printed into chat
* The information will also be printed to the `plugins/BossShopPro/ItemDataStorage.yml` file

**There are many different kinds of attributes you can use:**

**`type:<type>`**  
This defines the material of the item. .You can for example use 'type:1' or 'type:stone' in order to make your item stone.
* You can find a list of types here: [Link](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html)
* The setup tool auto-completes material names

**`amount:<number>`**  
This should be clear.

**`durability:<number>`**  
Durability does different things. For example it defines the damage of Armor/Weapons/Tools and it defines the color of wool.

**`custommodeldata:<number>`**  
Custom Model Data allows you to change the texture of an item (using a resource pack) based off the number you provide in the config. This is great if you have a resource pack for your server because you can design each item to have multiple different looks!

**`name:<name>`**
This is the displayed name of the item.
* Supported placeholders and symbols: [Link](https://www.spigotmc.org/wiki/bossshoppro-placeholders/)
You want an empty item name? A dirty workaround would be using color codes only: "name:&1".


lore:<line1#line2#line3>
This is the lore of the item.
You can use color codes like &4 (=DARK_RED) or &l (= BOLD).
You can "switch" to the next line using "#".

    Supported placeholders and symbols: [Link](https://www.spigotmc.org/wiki/bossshoppro-placeholders/)

All following ways allow you to create lores: