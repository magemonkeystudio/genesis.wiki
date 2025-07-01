# ⚙️ ItemData — Basic Attributes

This page documents the core building blocks of any item defined using Genesis's `ItemData`. These include the item type, amount, durability, and optional model overrides.

These fields are **required or foundational** for nearly every shop item or price.

---

## 🪨 `type`

Defines the **material** of the item.

```yaml
- type:DIAMOND
```

- Supports full material names (`STONE`, `DIAMOND_SWORD`) — use uppercase with underscores.
- Older numeric IDs like `type:1` (stone) are **deprecated**.
- Genesis parses this via `Material.valueOf()`, and logs errors if invalid.

✅ **Required**.

---

## 🔢 `amount`

Sets how many items to give or take.

```yaml
- amount:64
```

- Must be a positive integer.
- Interpreted via `ItemDataParser`, default is `1`.

✅ **Required for most items**.

---

## 💥 `durability`

Has **dual purposes** depending on item type:

1. Sets **damage** on tools/armor (pre-1.13).
2. Sets **color variant** for legacy materials (e.g., `WOOL`, `INK_SACK`).

```yaml
- durability:5
```

- Still supported in modern Genesis for backward compatibility.
- Replaced by other APIs for modern versions.

🛈 Optional — mainly used for legacy compatibility or color variants.

---

## 🎨 `custommodeldata`

Adds a **Custom Model Data** integer tag used by resource packs to swap textures.

```yaml
- custommodeldata:101
```

- Supported on Minecraft 1.14+ items with a custom resource pack.
- Recognized in Genesis via `ItemBuilder.setCustomModelData(...)`.

🛈 Optional — ignored if server/resource pack doesn't use it.

---

## ✅ Example: Basic ItemData

```yaml
Reward:
  - - type:DIAMOND
    - amount:3
    - name: '&bShiny Gem'
    - lore: '&7A precious reward'
    - custommodeldata:12
```

This defines a reward of 3 custom-styled diamonds.

---

## 🧪 Tips

- Use `/bs read` while holding an item to extract its full ItemData.
- Genesis logs invalid entries in `BugFinder.yml`.
- All attributes are case-insensitive, but consistent formatting is best.

---

📘 Next: [Display Attributes →](ItemData-Display)
