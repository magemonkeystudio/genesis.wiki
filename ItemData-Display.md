# 🖼️ ItemData — Display Attributes

These attributes define how your item appears to players in the GUI, including its name, lore, and visual flags. While optional, these are essential for making your shop polished and user-friendly.

---

## 🏷️ `name`

Sets the **display name** of the item.

```yaml
- name: '&b&lEpic Sword'
```

- Supports all standard Minecraft color codes (e.g., `&a`, `&l`, `&7`, etc.).
- Placeholders like `%player%` and `%price%` are supported.
- Empty names are allowed using a color code workaround (e.g., `name:&r`).

🛈 Optional — defaults to the item's material name if omitted.

---

## 📜 `lore`

Defines the item’s **lore** (description). You can write this in several formats:

### Option A: Inline string (classic)

```yaml
- lore: '&7First line#&aSecond line#&eThird line'
```

### Option B: Multiple `lore:` entries

```yaml
- lore: '&7First line'
- lore: '&aSecond line'
- lore: '&eThird line'
```

### Option C: Numbered lines (`lore1`, `lore2`, etc.)

```yaml
- lore1: '&7First line'
- lore2: '&aSecond line'
- lore3: '&eThird line'
```

- Lines split with `#` will appear as separate lines in the GUI.
- Genesis parses and merges all formats into a single lore list internally.

🛈 Optional — highly recommended for descriptive items.

---

## 🚫 `hideflags`

Hides item attributes from tooltips (e.g., enchantments, unbreakable tag).

```yaml
- hideflags:all
- hideflags:HIDE_ATTRIBUTES#HIDE_ENCHANTS
```

Supported flags (same as Bukkit enum `ItemFlag`):

- `HIDE_ATTRIBUTES`
- `HIDE_ENCHANTS`
- `HIDE_UNBREAKABLE`
- `HIDE_DESTROYS`
- `HIDE_PLACED_ON`
- `HIDE_POTION_EFFECTS`
- `all` — hides everything

🛈 Optional — prevents visual clutter.

---

## 🧱 `unbreakable`

Makes the item **unbreakable** (no durability loss).

```yaml
- unbreakable:true
```

- Available only on Spigot-based servers (requires `ItemMeta.setUnbreakable(true)`).
- Works on tools, armor, and weapons.

🛈 Optional — especially useful for decorative or infinite-use items.

---

## ✅ Example: Display Attributes

```yaml
Reward:
  - - type:DIAMOND_SWORD
    - amount:1
    - name: '&b&lKnight Blade'
    - lore: '&7Forged for a true warrior#&6Durable and deadly'
    - hideflags:all
    - unbreakable:true
```

---

## 🧪 Tips

- You can combine any of the lore formats freely; Genesis merges them cleanly.
- For dynamic displays, placeholders like `%shopitemname%` or `%price%` work inside names and lores.

---

📘 Next: [Enchantments →](ItemData-Enchantments)
