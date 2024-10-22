## ItemData Requirements

ItemData should contain at least two attributes: the material type and the amount.

```yaml
type: STONE
amount: 10
```

---

## Troubleshooting Item Reproduction

If you're having trouble reproducing an item, you can use the following command in-game:

```bash
/shop read
```

While holding the item, this command will display how the item is configured in chat and additionally save the item data in the `plugins/Genesis/ItemDataStorage.yml` file.

## Attributes in ItemData

There are many different attributes you can use when defining items in Genesis (formerly BossShopPro).

### `type:<type>`
Defines the material of the item. You can use `type:1` or `type:stone` to set your item to stone.

- You can find a list of types [here](#).
- The setup tool auto-completes material names.

### `amount:<number>`
Defines the number of items. This attribute is straightforward.

### `durability:<number>`
The durability attribute serves different functions:
- For armor, weapons, and tools, it determines the item's damage.
- For certain materials like wool, it defines the color.

### `custommodeldata:<number>`
This attribute allows you to change the texture of an item (using a resource pack) based on the number you provide. This is useful if your server has a custom resource pack, allowing you to design items with multiple appearances.

### `name:<name>`
This sets the displayed name of the item.

- Supported placeholders and symbols: [Link](#).
- To create an empty item name, you can use color codes only, like `"name:&1"`.

### `lore:<line1#line2#line3>`
This defines the lore (description) of the item, using color codes like `&4` for DARK_RED or `&l` for BOLD. You can move to the next line using `#`.

- Supported placeholders and symbols: [Link](#).

### Lore Creation Examples
You can create lore in various ways:
```yaml
lore:
  - '&7This is a description line'
  - '&fAnother description line'
```
```yaml
lore: '&7First line#&fSecond line#&eThird line'
```
---
```yaml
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
### `enchantment:<enchantment name>#<level>`

Use this attribute to enchant your item. You can specify the enchantment name and its level. 

**Example:**
```yaml
enchantment: damage_all#5  # This adds Sharpness V to the item.
```
or
```yaml
enchantment: 16#5  # This also adds Sharpness V using the enchantment ID.
```

- You can find a list of enchantments [here](#).
- The setup tool auto-completes enchantment names.

---
<details>
  <summary>Click to expand: BossShopPro (BSP v2.0.0 [BETA])</summary>

  ###################################################
  ##        For The Use of BossShopPro             ##
  ##             BSP v2.0.0 [BETA])                ##
  ###################################################

  # Armor Enchants
  ID:0 | MINECRAFT:PROTECTION  
  ID:1 | MINECRAFT:FIRE_PROTECTION  
  ID:2 | MINECRAFT:FEATHER_FALLING  
  ID:3 | MINECRAFT:BLAST_PROTECTION  
  ID:4 | MINECRAFT:PROJECTILE_PROTECTION  
  ID:5 | MINECRAFT:RESPIRATION  
  ID:6 | MINECRAFT:AQUA_AFFINITY  
  ID:7 | MINECRAFT:THORNS  
  ID:8 | MINECRAFT:DEPTH_STRIDER  
  ID:9 | MINECRAFT:FROST_WALKER  
  ID:10 | MINECRAFT:BINDING_CURSE  

  # Sword Enchants
  ID:16 | MINECRAFT:SHARPNESS  
  ID:17 | MINECRAFT:SMITE  
  ID:18 | MINECRAFT:BANE_OF_ARTHROPODS  
  ID:19 | MINECRAFT:KNOCKBACK  
  ID:20 | MINECRAFT:FIRE_ASPECT  
  ID:21 | MINECRAFT:LOOTING  
  ID:22 | MINECRAFT:SWEEPING  

  # Tools Enchants
  ID:32 | MINECRAFT:EFFICIENCY  
  ID:33 | MINECRAFT:SILK_TOUCH  
  ID:34 | MINECRAFT:UNBREAKING  
  ID:35 | MINECRAFT:FORTUNE  

  # Bow Enchants
  ID:48 | MINECRAFT:POWER  
  ID:49 | MINECRAFT:PUNCH  
  ID:50 | MINECRAFT:FLAME  
  ID:51 | MINECRAFT:INFINITY  

  # Fishing Rod Enchants
  ID:61 | MINECRAFT:LUCK_OF_THE_SEA  
  ID:62 | MINECRAFT:LURE  

  # Trident Enchants
  ID:65 | MINECRAFT:LOYALTY  
  ID:66 | MINECRAFT:IMPALING  
  ID:67 | MINECRAFT:RIPTIDE  
  ID:68 | MINECRAFT:CHANNELING  

  # Most Items Enchants
  ID:70 | MINECRAFT:MENDING  
  ID:71 | MINECRAFT:VANISHING_CURSE  

</details>
### `color:<red number>#<green number>#<blue number>`

Use this attribute to dye your item (works with leather armor, potions, and other colorable materials).

**Example:**
```yaml
color:110#10#140
```
Define the red, green, and blue values for the item's color.

- You can find a list of RGB colors [here](http://www.farb-tabelle.de/de/farbtabelle.htm).

---

### `potion:<potion name>#<extended? true/false>#<upgraded? true/false>`

This allows you to add vanilla potion effects to items. It can be used on items that support potion effects, including tipped arrows.

**Example:**
```yaml
potion: MUNDANE#true#false
```
This makes the item a **Mundane I** potion with extended duration.

- You can find a list of Potion types [here](#).
- The setup tool allows you to choose between existing potion types quickly.

---

### `potioneffect:<potion name>#<level>#<time in seconds>`

This allows you to add custom potion effects to items. Can be used on items that support potion effects.

**Example:**
```yaml
potioneffect: STRENGTH#1#600
```
This adds a **Strength II** potion effect lasting 10 minutes.

- You can find a list of Potion effect types [here](#).

---

### `playerhead:<name>`

This allows you to set the name of player heads. **Important**: This can only be used on skulls (`SKULL_ITEM`).

**Example:**
```yaml
playerhead: Herobrine
```
This turns the skull into a **Herobrine head**.

- To get player heads, set the material to `SKULL_ITEM` (`type: SKULL_ITEM`).
- Make sure to use `"durability:3"` for Spigot 1.13.* or below.
```yaml
  - type:PLAYER_HEAD
  - durability:3 # if you use Spigot 1.13.* or below
  - 'playerhead: %player%'
```
### `customskull:<texture/mojang skin url>`

This allows you to give skulls custom, fixed textures that do not change when a player changes their skin. Once the texture is loaded by the player's client, it will remain cached and instantly displayed whenever the player re-opens the shop.

- You can find textures at [Link](#) or [Link2](#).
- Simply click a head and copy the texture value that is contained in the resulting string.

**Example:**
```yaml
customskull: http://textures.minecraft.net/texture/xxxxxxxxxxxxxxxxxxxxxx
```

This ensures the skull keeps the same appearance regardless of any player skin changes.

---

