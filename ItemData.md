## Overview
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
## Type
This `type:<type>` defines the material of the item. .You can for example use 'type:1' or 'type:stone' in order to make your item stone.
* You can find a list of types here: [Link](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html)
* The setup tool auto-completes material names
## Amount
This `amount:<number>` should be clear.
## Durability
This `durability:<number>`  does different things. For example it defines the damage of Armor/Weapons/Tools and it defines the color of wool.
## Custom Model Data
Custom Model Data `custommodeldata:<number>` allows you to change the texture of an item (using a resource pack) based off the number you provide in the config. This is great if you have a resource pack for your server because you can design each item to have multiple different looks!
## Name
This `name:<name>` is the displayed name of the item.
* Supported placeholders and symbols: [Link](https://www.spigotmc.org/wiki/bossshoppro-placeholders/)
* This allows you to have an empty line: "name:&1".
## Lore
This `lore:<line1#line2#line3>` is the lore of the item.
* You can use color codes like &4 (=DARK_RED) or &l (= BOLD).
* You can "switch" to the next line using "#".
* Supported placeholders and symbols: [Link](https://www.spigotmc.org/wiki/bossshoppro-placeholders/)
  
**All following ways allow you to create lores:**  
```yaml
item:
- 'name:Name of item'
- 'lore1:Line 1'
- 'lore2:Line 2'
- 'lore4:Line 4'
- 'lore5:Line 5'

A) (traditional)
item:
- 'name:Name of item'
- 'lore:Line 1#Line 2##Line 4#Line 5'

B) (other)
item:
- 'name:Name of item'
- 'lore:Line 1'
- 'lore:Line 2'
- 'lore:'
- 'lore:Line 4'
- 'lore:Line 5'
```
## Enchantments
Use this `enchantment:<enchantment name>#<level>` attribute to enchant your item.
^Example: `enchantment:damage_all#5` or `enchantment:16#5` <- This would add Sharpness V to your item.
* Here you can find a list of Enchantments: [Link](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/enchantments/Enchantment.html)
* The setup tool auto-completes enchantment names