# ✨ ItemData — Enchantments

You can use the `enchantment` attribute to apply one or more enchantments to an item. These enchantments will display properly in the item lore and apply real effects when the item is used.

---

## 🔮 `enchantment:<enchant>#<level>`

Adds an enchantment at the specified level.

```yaml
- enchantment:SHARPNESS#5
```

or using the legacy numeric ID format:

```yaml
- enchantment:16#5
```

- Both the enchantment name and level are case-insensitive.
- You can add multiple `enchantment:` lines for multiple enchants.
- Genesis supports names via `Enchantment.getByName(...)` and by ID for legacy versions.
- Invalid entries are caught and logged to `BugFinder.yml`.

---

## 🧙 Supported Enchantment Names (1.13+)

Use standard Bukkit names, like:

| Name               | Description               |
|--------------------|---------------------------|
| SHARPNESS          | Extra melee damage        |
| EFFICIENCY         | Faster block breaking     |
| UNBREAKING         | Chance to not use durability |
| FORTUNE            | More drops                |
| LOOTING            | Better mob drops          |
| MENDING            | Repair with XP            |
| PROTECTION         | General damage reduction  |

📌 See [Spigot Enchantment list](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/enchantments/Enchantment.html) for all supported names.

---

## 🧪 Example: Multiple Enchantments

```yaml
Reward:
  - - type:DIAMOND_SWORD
    - amount:1
    - enchantment:SHARPNESS#5
    - enchantment:UNBREAKING#3
    - enchantment:LOOTING#2
    - name: '&bEnchanted Blade'
    - lore: '&7Cuts through anything'
```

Genesis will apply all enchantments correctly and validate them based on the item type.

---

## 🧩 Notes

- All enchantments are applied safely using Bukkit APIs — no NMS or unsafe tags.
- You cannot apply an enchantment that is invalid for the given item unless using an Addon.

---

📘 Next: [Potion Data →](ItemData-Potions)
