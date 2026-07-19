## ItemMeta
Each time you are using a `MenuItem`, `PriceType: ITEM` or `RewardType: ITEM`, those items are possible to be configured with further item-meta. This is especially useful, if you want to achieve things like:
- Set custom name and lore
- Items with specific enchantments
- Items with hidden flags (no enchanments shown, no colour, etc.)
- Customize with ArmorTrims
- And many more!

### Meta-Types
First of all, here's the full list of available configuration options:
| Meta Type         | Description                                  | Reference |
|-------------------|----------------------------------------------|-----------|
| `type`            | The material of the item                     | [ref](#-type) |
| `amount`          | Core item amount                             | [ref](#-amount) |
| `durability`      | Legacy durability / data value               | [ref](#-durability) |
| `custommodeldata` | Custom model data for resource packs         | [ref](#-custommodeldata) |
| `name`            | Display name                                 | [ref](#-name) |
| `lore`            | Display lore / description                   | [ref](#-lore) |
| `enchantment`     | Add enchantments                             | [ref](#-enchantment) |
| `color`           | RGB color for dyeables                       | [ref](#-color) |
| `potion`          | Vanilla base potion settings                 | [ref](#-potion) |
| `potioneffect`    | Custom potion effects                        | [ref](#-potioneffect) |
| `playerhead`      | Player skulls (head by player name)          | [ref](#-playerhead) |
| `customskull`     | Base64 texture-based skulls                  | [ref](#-customskull) |
| `mobspawner`      | Spawner preset                               | [ref](#-mobspawner) |
| `monsteregg`      | Monster egg preset                           | [ref](#-monsteregg) |
| `hideflags`       | Hide enchantments/attributes                 | [ref](#-hideflags) |
| `unbreakable`     | Makes item unbreakable                       | [ref](#-unbreakable) |
| `book`            | Written book title and author                | [ref](#-book) |
| `bookpage`        | Written book page content                    | [ref](#-bookpage) |
| `armortrim`       | Armor-Trims for armor-design                 | [ref](#-armortrim) |

---

#### 🪨 `type`
**Syntax**: `type:<material>`

Defines the **material** of the item.

```yaml
- type:DIAMOND
````

* Supports full material names (`STONE`, `DIAMOND_SWORD`) — use uppercase with underscores.
* Older numeric IDs like `type:1` (stone) are **deprecated**.
* Genesis parses this via `Material.valueOf()`, and logs errors if invalid.

✅ **Required**.

##### 🧩 Addon items

Instead of a vanilla material, `type` also accepts an item from a supported addon plugin using the syntax:

```
type:<plugin>/<id>
```

```yaml
- type:itemsadder/mypack:ruby_sword
- type:mythicmobs/EpicSword
- type:magiccosmetics/wings_dragon
- type:divinity/my_divinity_item
```

Supported `<plugin>` values, and what `<id>` should be:

| Plugin | `<id>` format | Example |
|--------|---------------|---------|
| `itemsadder` | The ItemsAdder `namespace:item_id` | `type:itemsadder/mypack:ruby_sword` |
| `mythicmobs` | The MythicMobs item's internal ID | `type:mythicmobs/EpicSword` |
| `magiccosmetics` | The MagicCosmetics item ID | `type:magiccosmetics/wings_dragon` |
| `divinity` (alias `prorpgitems`) | The Divinity item ID | `type:divinity/my_divinity_item` |

If the addon plugin isn't installed, the item can't be found, or `<plugin>` isn't one of the values above, Genesis logs a warning in `BugFinder.yml` and leaves the item unchanged.

---

#### 🔢 `amount`

**Syntax**: `amount:<number>`

Sets how many items to give or take.

```yaml
- amount:64
```

* Must be a positive integer.
* Interpreted via `ItemDataParser`, default is `1`.

✅ **Required for most items**.

---

#### 💥 `durability`

**Syntax**: `durability:<number>`

Has **dual purposes** depending on item type:

1. Sets **damage** on tools/armor (pre-1.13).
2. Sets **color variant** for legacy materials (e.g., `WOOL`, `INK_SACK`).

```yaml
- durability:5
```

* Still supported in modern Genesis for backward compatibility.
* Replaced by other APIs for modern versions.

🛈 Optional — mainly used for legacy compatibility or color variants.

---

#### 🎨 `custommodeldata`

**Syntax**: `custommodeldata:<number>`

Adds a **Custom Model Data** integer tag used by resource packs to swap textures.

```yaml
- custommodeldata:101
```

* Supported on Minecraft 1.14+ items with a custom resource pack.
* Recognized in Genesis via `ItemBuilder.setCustomModelData(...)`.

🛈 Optional — ignored if server/resource pack doesn't use it.

---

#### 🏷️ `name`

**Syntax**: `name:<text>`

Sets the **display name** of the item.

```yaml
- name: '&b&lEpic Sword'
```

* Supports all standard Minecraft color codes (e.g., `&a`, `&l`, `&7`, etc.).
* Placeholders like `%player%` and `%price%` are supported.
* Empty names are allowed using a color code workaround (e.g., `name:&r`).

🛈 Optional — defaults to the item's material name if omitted.

---

#### 📜 `lore`

**Syntax**: `lore:<text>` or `lore1:<text>`, `lore2:<text>`, ...

Defines the item’s **lore** (description). You can write this in several formats:

**Option A: Inline string (classic)**

```yaml
- lore: '&7First line#&aSecond line#&eThird line'
```

**Option B: Multiple `lore:` entries**

```yaml
- lore: '&7First line'
- lore: '&aSecond line'
- lore: '&eThird line'
```

**Option C: Numbered lines (`lore1`, `lore2`, etc.)**

```yaml
- lore1: '&7First line'
- lore2: '&aSecond line'
- lore3: '&eThird line'
```

* Lines split with `#` will appear as separate lines in the GUI.
* Genesis parses and merges all formats into a single lore list internally.

🛈 Optional — highly recommended for descriptive items.

---

#### 🚫 `hideflags`

**Syntax**: `hideflags:<flag>` or `hideflags:<flag>#<flag>`

Hides item attributes from tooltips (e.g., enchantments, unbreakable tag).

```yaml
- hideflags:all
- hideflags:HIDE_ATTRIBUTES#HIDE_ENCHANTS
```

Supported flags (same as Bukkit enum `ItemFlag`):

* `HIDE_ATTRIBUTES`
* `HIDE_ENCHANTS`
* `HIDE_UNBREAKABLE`
* `HIDE_DESTROYS`
* `HIDE_PLACED_ON`
* `HIDE_POTION_EFFECTS`
* `all` — hides everything

🛈 Optional — prevents visual clutter.

**🔗 Reference Links**
- [ItemFlags](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/ItemFlag.html)

---

#### 🧱 `unbreakable`

**Syntax**: `unbreakable:true|false`

Makes the item **unbreakable** (no durability loss).

```yaml
- unbreakable:true
```

* Available only on Spigot-based servers (requires `ItemMeta.setUnbreakable(true)`).
* Works on tools, armor, and weapons.

🛈 Optional — especially useful for decorative or infinite-use items.

---

#### 🔮 `enchantment`

**Syntax**: `enchantment:<enchant>#<level>`

Adds an enchantment at the specified level.

```yaml
- enchantment:SHARPNESS#5
```

or using the legacy numeric ID format:

```yaml
- enchantment:16#5
```

* Both the enchantment name and level are case-insensitive.
* You can add multiple `enchantment:` lines for multiple enchants.
* Genesis supports names via `Enchantment.getByName(...)` and by ID for legacy versions.
* Invalid entries are caught and logged to `BugFinder.yml`.

---

**Supported Enchantment Names (1.13+)**

Use standard Bukkit names, like:

| Name       | Description                  |
| ---------- | ---------------------------- |
| SHARPNESS  | Extra melee damage           |
| EFFICIENCY | Faster block breaking        |
| UNBREAKING | Chance to not use durability |
| FORTUNE    | More drops                   |
| LOOTING    | Better mob drops             |
| MENDING    | Repair with XP               |
| PROTECTION | General damage reduction     |

📌 See [Spigot Enchantment list](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/enchantments/Enchantment.html) for all supported names.

---

#### 🔹 `color`

**Syntax**: `color:<red>#<green>#<blue>`

Defines a custom RGB color for items like leather armor, potions, and banners.

```yaml
- color:255#105#180
```

This example creates a bright pink color.

* Each value ranges from `0` to `255`.
* Works on items using Bukkit’s `LeatherArmorMeta`, `PotionMeta`, and some banners.
* Genesis supports this via the `ColorParser` in `ItemDataReader`.

Use an [RGB color picker](https://www.rapidtables.com/web/color/RGB_Color.html) to find your desired values.

---

#### 🧴 `potion`

**Syntax**: `potion:<type>#<extended>#<upgraded>`

Applies a **base potion** effect. Only usable on valid potion containers.
Example:

```yaml
- type:POTION
- potion:SPEED#true#false
```

* `SPEED` is the base potion effect.
* `extended:true` makes it last longer.
* `upgraded:true` increases its strength.
* You can’t use both `extended:true` and `upgraded:true` at the same time for most effects.

---

#### 🧬 `potioneffect`

**Syntax**: `potioneffect:<type>#<amplifier>#<duration_seconds>`

Applies a **custom potion effect** with any amplifier and duration.

```yaml
- type:SPLASH_POTION
- potioneffect:STRENGTH#1#600
```

This adds **Strength II** for **10 minutes** to the potion.
These effects stack with or override the base `potion:` type depending on the item and Minecraft version.

You can chain multiple `potioneffect:` entries:

```yaml
- potioneffect:SPEED#0#60
- potioneffect:INVISIBILITY#1#120
```

**🔗 Reference Links**

* **Base Potion Types**: [PotionType](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/potion/PotionType.html)
* **Potion Effect Types**: [PotionEffectType](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/potion/PotionEffectType.html)

---

#### 🧍 `playerhead`

**Syntax**: `playerhead:<playername>`

Displays the head of a real Minecraft player. Texture will update if the player changes skins.

```yaml
- playerhead:Herobrine
```

---

#### 🖼️ `customskull`

**Syntax**: `customskull:<Base64TextureString>`

Applies a static texture from Mojang's skin servers via a Base64-encoded texture URL. The texture remains fixed regardless of player changes.

```yaml
- customskull:eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6...
```

* Never truncate this string.
* You can get them at [minecraft-heads.com/custom/heads](https://minecraft-heads.com/custom/heads)
* Or by using `/bs read` on an existing skull

---

#### 🧪 `mobspawner`

**Syntax**: `mobspawner:<mob>`

Creates a mob spawner. Requires **SilkSpawners** or **EpicSpawners**.

```yaml
- type:SPAWNER
- mobspawner:ZOMBIE
```

* For **EpicSpawners**, use your internal spawner ID.

---

#### 🥚 `monsteregg`

**Syntax**: `monsteregg:<mob>`

Gives a spawn egg for a specific mob.

```yaml
- type:MONSTER_EGG
- monsteregg:SKELETON
```

Some versions may use `SPAWN_EGG` instead. Older builds require `durability:<mob id>`.

---

#### 📕 `book`

**Syntax**: `book:<title>#<author>`

Sets the book's display title and author.

```yaml
- type:WRITTEN_BOOK
- book:&lExample Book#&6ServerName
```

Supports color codes and symbols.

---

#### 📄 `bookpage`

**Syntax**: `bookpage:<page>#<text>`

Adds content to a specific page. Each entry creates a new line.

```yaml
- bookpage:1#Welcome to the server!
- bookpage:1#&7Here are some things you should know:
- bookpage:2#&61. Respect others
- bookpage:2#&62. No griefing
```

You can repeat `bookpage:<page>#<text>` multiple times to format multi-line content.

---

#### 📜 `armortrim`

**Syntax**: `armortrim:<pattern>#<material>`

Adds armor trims to the material if it is an armor type

```yaml
- armortrim:bolt#gold
- armortrim:flow#redstone
```

**🔗 Reference Links**

* **Trim Pattern Types**: [TrimPattern](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/meta/trim/TrimPattern.html)
* **Trim Material Types**: [TrimMaterial](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/meta/trim/TrimMaterial.html)

---

### ItemMeta-Reader

If you dont know about a specific item meta of your items ingame, you can use the `/genesis read` command while holding that item in you main hand. The data will then be stored under `plugins/Genesis/ItemDataStorage.yml`, allowing you to copy it out for your shop configuration.

### Complex Item Examples

W.I.P
