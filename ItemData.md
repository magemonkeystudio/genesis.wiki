# 🧱 ItemData — Genesis Item Definition System

Genesis uses **ItemData** to define custom items in shops, prices, and rewards. This structured list allows full control over item properties like material, amount, name, lore, durability, enchantments, potions, and more.

Each item is defined as a YAML list of attributes. You can use any number of attributes — the order doesn't matter. Invalid entries are logged to `BugFinder.yml`.

---

## 🔧 Basic Syntax

```yaml
- type:DIAMOND
- amount:5
- name:&bShiny Reward
```

---

## 🧪 How to Get ItemData In-Game

To extract ItemData from an item you’re holding:

```text
/bs read
```

This shows the data in chat and saves it to:

```
plugins/Genesis/ItemDataStorage.yml
```

---

## 📂 ItemData Reference Pages

Each attribute is documented in full detail with examples:

| Attribute Type        | Description                                  | Page                                  |
|-----------------------|----------------------------------------------|----------------------------------------|
| `type`                | The material of the item                     | [Basic Attributes](ItemData-Basic)     |
| `amount`, `durability`, `custommodeldata` | Core stats                     | [Basic Attributes](ItemData-Basic)     |
| `name`, `lore`        | Display name and lore                        | [Display Attributes](ItemData-Display) |
| `enchantment`         | Add enchantments                             | [Enchantments](ItemData-Enchantments)  |
| `color`               | RGB color for dyeables                       | [Colors](ItemData-Colors)              |
| `potion`, `potioneffect` | Vanilla and custom potion effects        | [Potions](ItemData-Potions)            |
| `playerhead`          | Player skulls (head by player name)          | [Skulls](ItemData-Skulls)              |
| `customskull`         | Base64 texture-based skulls                  | [Skulls](ItemData-Skulls)              |
| `mobspawner`          | Spawner preset                               | [Special Items](ItemData-Special)      |
| `monsteregg`          | Monster egg preset                           | [Special Items](ItemData-Special)      |
| `hideflags`           | Hide enchantments/attributes                 | [Flags](ItemData-Flags)                |
| `unbreakable`         | Makes item unbreakable                       | [Flags](ItemData-Flags)                |
| `book`, `bookpage`    | Written book title and content               | [Books](ItemData-Books)                |
| `armortrim`           | Armor-Trims for armor-design                 | [ArmorTrims] (ItemData-ArmorTrims)     |
---

📌 Be sure to check each subpage for:

- Supported formats
- Cross-checked YAML examples
- Edge case notes
- Genesis-specific behavior
