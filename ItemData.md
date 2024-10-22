## Overview
**ItemData should contain at least two things: material type and amount.**  
```yaml
- 'type:STONE'
- amount:10
```
**Having problems reproducing an item?**
* Simply type **`/shop read`** in game while holding an item. 
* The information will be printed into chat
* The information will also be printed to the `plugins/BossShopPro/ItemDataStorage.yml` file

**There are many different kinds of attributes you can use:**
## Type
This **`type:<type>`** defines the material of the item. .You can for example use **'type:1'** or **'type:stone'** in order to make your item stone.
* You can find a list of types here: [Link](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html)
* The setup tool auto-completes material names
## Amount
This **`amount:<number>`** should be clear.
## Durability
This **`durability:<number>`**  does different things. For example it defines the damage of Armor/Weapons/Tools and it defines the color of wool.
## Custom Model Data
Custom Model Data **`custommodeldata:<number>`** allows you to change the texture of an item (using a resource pack) based off the number you provide in the config. This is great if you have a resource pack for your server because you can design each item to have multiple different looks!
## Name
This **`name:<name>`** is the displayed name of the item.
* Supported placeholders and symbols: [Link](https://www.spigotmc.org/wiki/bossshoppro-placeholders/)
* This allows you to have an empty **`line: name:&1`**
## Lore
This **`lore:<line1#line2#line3>`** is the lore of the item.
* You can use color codes like **`&4`** (=DARK_RED) or **`&l`** (= BOLD).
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
Use this **`enchantment:<enchantment name>#<level>`** attribute to enchant your item.
* Example: **`enchantment:damage_all#5`** or **`enchantment:16#5`** <- This would add Sharpness V to your item.
* Here you can find a list of Enchantments: [Link](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/enchantments/Enchantment.html)
* The setup tool auto-completes enchantment names
## Color
Use **`color:<red number>#<green number>#<blue number>`** this attribute to dye your item (works with leather armor, potions and other colorable material).
* Example: **`color:110#10#140`**
* You can find a list of RGB colors [here](http://www.farb-tabelle.de/de/farbtabelle.htm)
## Potion
This **`potion:<potion name>#<extended? true/false>#<upgraded> <true/false>`** allows you to add vanilla potion effects to items. 
* Can be used on items which support potioneffects only including even tipped arrows!
* Example: **`potion:MUNDANE#true#false`** <- This would make the item a mundane I potion with extended duration.
* Here you can find a list of Potion types: [Link](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/potion/PotionType.html)
* The setup tool allows to choose between the existing potion types quickly
## Potion Effect
This **`potioneffect:<potion name>#<level>#<time in seconds>`** allows you to add custom potion effects to items.
* Can be used on items which support potioneffects only!
* Example: **`potioneffect:STRENGTH#1#600`** <- This would add a strength II potion effect which would last 10 minutes.
* Here you can find a list of Potion effect types: [Link](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/potion/PotionEffectType.html)
* The setup tool allows to choose between the existing potion effect types quickly
## Player Head
* This **`playerhead:<name>`** allows you to set the name of skulls.
* IMPORTANT: You can only use this attribute on skulls **`SKULL_ITEM`**
* Example: **``playerhead:Herobrine``** <- This would transform the skull into a Herobrine head.
* IMPORTANT: In order to get Playerheads you need to set the material to **`SKULL_ITEM`**.
* Also, make sure to use ``durability:3`` if you use Spigot 1.13.* or below.
```yaml
  - type:PLAYER_HEAD
  - durability:3 # if you use Spigot 1.13.* or below
  - 'playerhead: %player%'
```
## Custom Skull
This **`customskull:<texture/mojang skin url>`** allows you to give skulls custom and fix textures which do not change when a player changes his skin. Once loaded by the client of the player these textures will stay loaded and are instantly displayed whenever the player re-opens the shop. 
* You can find textures here: [Link](http://heads.freshcoal.com/), [Link2](https://minecraft-heads.com/).
* Simply click a head and copy the texture value that is contained in the resulting string.
```yaml

  - type:PLAYER_HEAD
  - durability:3 # if you use Spigot 1.13.* or below
  - customskull:eyJ0aW1lc3RhbXAiOjE1NjM4OTg0MDQ0MzksInByb2ZpbGVJZCI6IjI4YTM4MjI4NjM4MjQwOWRhN2JkYTBkOGI2ZjBhYTk1IiwicHJvZmlsZU5hbWUiOiJBcmtvYmF0IiwidGV4dHVyZXMiOnsiU0tJTiI6eyJ1cmwiOiJodHRwOi8vdGV4dHVyZXMubWluZWNyYWZ0Lm5ldC90ZXh0dXJlLzEzOTAzNTkwMWM5YmIwM2VkNjlmY2MzMWM0YjYyNjgyODllMWE4MjZhZTgzMzI3ZmMyMWIwYjBkNDQzYzY1YjcifX19=
```
Mob Spawner
This **`mobspawner:<mob name>`** allows you to make your item a working mobspawner with a pre-set mob type.
* Requires the plugin [SilkSpawners](http://dev.bukkit.org/bukkit-plugins/silkspawners) or [EpicSpawners](https://www.spigotmc.org/resources/epicspawners-the-ultimate-spawner-plugin.32430/).
* If you use EpicSpawners use the spawner identifier in the **`EpicSpawners/spawners.yml`** file instead of the Spigot mob name.
* Note: do not change the name of the spawner, otherwise it will turn into a pig spawner.
* List of available entity names: [Link](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/EntityType.html)
##Monster Egg
This `**monsteregg:<mob name>**` allows making items a working monsteregg with a pre-set mobtype.
* Requires the plugin [SilkSpawners](http://dev.bukkit.org/bukkit-plugins/silkspawners).
* List of available entity names: [Link](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/EntityType.html)
## Flags
**`hideflags:<flag1#flag2#flag3>`**
Use **`hideflags:<flag1#flag2#flag3>`** for a fast way to hide flags. 
* Examples:
  * hideflags:all
  * hideflags:HIDE_ATTRIBUTES
  * hideflags:HIDE_ATTRIBUTES#HIDE_ENCHANTS
  * Here you get a list of available flag names: [Link](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/ItemFlag.html)
## Unbreakable
* Makes the item completely unbreakable.
* Useful for adventure maps for example.
```yaml
    - unbreakable:true
    - name:&f[&9&l%shopitemname%&f]
#Make Sure Its on top Of Item Name (Tested On Spigot)
```
## Book
This **`book:<title>#<author>`** adds title and author name to a written book.
* Supports color codes and symbols.

This **`bookpage:<page>#<text>`** adds text to the given book page.
* Can be used multiple times per page in order to force a new line.
* Example:
```yaml
    RewardType: ITEM
    Reward:
    - - type:WRITTEN_BOOK
      - amount:1
      - 'book:&lExample Book#&6Black_ixx'
      - bookpage:1#Hello World. This is some text at page 1.&0
      - bookpage:1#&0
      - bookpage:1#&0Color codes:&0
      - bookpage:1#&0&11 &22 &33 &44 &55 &66 &77 &88 &99 &00 &aa &bb &cc &dd &ee &ff&r &kk&r &ll&r &mm&r &nn&r &oo&r &rr&0
      - bookpage:1#&0
      - bookpage:1#&0
      - bookpage:1#&0
      - bookpage:1#&0
      - bookpage:1#&0
      - bookpage:1#&0
      - bookpage:1#&0
      - bookpage:1#&0End of page 1.
      - bookpage:2#&4&l&nRules&0
      - bookpage:2#&0- Do not &csteal&0
```