ItemData should contain at least two things: material type and amount.

- 'type:STONE'
- amount:10
  
**Having problems reproducing an item?**  
Simply type "/bs read" ingame while holding an item. [BossShopPro ](https://www.spigotmc.org/resources/bossshoppro-the-most-powerful-chest-gui-shop-menu-plugin.222/)will show you how the item is built up in chat and additionally save the itemdata of the item in the "plugins/BossShopPro/ItemDataStorage.yml" file. new!  
  
**There are many different kinds of attributes you can use:**
  
type:<type>
This defines the material of the item. You can for example use 'type:1' or 'type:stone' in order to make your item stone.  
* You can find a list of types here: [Link](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html)
* The setup tool auto-completes material names  
  
**amount:<number> ** 
This should be clear.  

**durability:<number>**  
Durability does different things. For example it defines the damage of Armor/Weapons/Tools and it defines the color of wool.  
  
**custommodeldata:<number>**  
Custom Model Data allows you to change the texture of an item (using a resource pack) based off the number you provide in the config. This is great if you have a resource pack for your server because you can design each item to have multiple different looks!  
  
**name:<name>**  
This is the displayed name of the item.  
* Supported placeholders and symbols: [Link](https://www.spigotmc.org/wiki/bossshoppro-placeholders/)
_You want an empty item name? A dirty workaround would be using color codes only: "name:&1"._  
  
**lore:<line1#line2#line3>**
This is the lore of the item.  
You can use color codes like &4 (=DARK_RED) or &l (= BOLD).  
You can "switch" to the next line using "#".  
* Supported placeholders and symbols: [Link](https://www.spigotmc.org/wiki/bossshoppro-placeholders/)
All following ways allow you to create lores:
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
**enchantment:<enchantment name>#<level>**
Use this attribute to enchant your item.
Example: 'enchantment:damage_all#5' or 'enchantment:16#5' <- This would add Sharpness V to your item.
* Here you can find a list of Enchantments: [Link](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/enchantments/Enchantment.html)
* The setup tool auto-completes enchantment names
  
**color:<red number>#<green number>#<blue number>**  
Use this attribute to dye your item (works with leather armor, potions and other colorable material).  
Example: 'color:110#10#140'  
How does it work? Well, just define how red/green/blue the color shall be. You can find a list of RGB colors here: http://www.farb-tabelle.de/de/farbtabelle.htm  
  
**potion:<potion name>#<extended? true/false>#<upgraded? <true/false>**  
This allows you to add vanilla potion effects to items. Can be used on items which support potioneffects only including even tipped arrows!
Example: 'potion:MUNDANE#true#false' <- This would make the item a mundane I potion with extended duration.  
* Here you can find a list of Potion types: [Link](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/potion/PotionType.html)
* The setup tool allows to choose between the existing potion types quickly



potioneffect:<potion name>#<level>#<time in seconds>
This allows you to add custom potion effects to items. Can be used on items which support potioneffects only!
Example: 'potioneffect:STRENGTH#1#600' <- This would add a strength II potion effect which would last 10 minutes.

    Here you can find a list of Potion effect types: [Link](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/potion/PotionEffectType.html)
    The setup tool allows to choose between the existing potion effect types quickly

playerhead:<name>
This allows you to set the name of skulls. IMPORTANT: You can only use this attribute on skulls ("SKULL_ITEM").
Example: 'playerhead:Herobrine' <- This would transform the skull into a Herobrine head. IMPORTANT: In order to get Playerheads you need to set the material to SKULL_ITEM ("type:SKULL_ITEM"). Also, make sure to use "durability:3" if you use Spigot 1.13.* or below.