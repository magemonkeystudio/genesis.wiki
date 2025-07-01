# 🚩 ItemData — HideFlags and Unbreakable

This page explains how to control **hidden attributes** using flags.

---

## 🛡️ `hideflags:<flag1#flag2#...>`

Hides visual traits like enchantments, attributes, etc.  
Use `hideflags:all` to hide everything.

```yaml
- hideflags:all
```

Or select specific flags:

```yaml
- hideflags:HIDE_ATTRIBUTES#HIDE_ENCHANTS
```

🧾 Available Flags:
- `HIDE_ATTRIBUTES`
- `HIDE_ENCHANTS`
- `HIDE_UNBREAKABLE`
- `HIDE_DESTROYS`
- `HIDE_PLACED_ON`
- `HIDE_POTION_EFFECTS`

---

## 🪓 `unbreakable:true`

Makes the item fully unbreakable.

```yaml
- unbreakable:true
```

You can still add durability visually via `lore:` for RP purposes.

⚠️ Supported only on Spigot and compatible forks.
