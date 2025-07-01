# 🎨 ItemData — Colors

This page explains how to apply custom RGB coloring to items that support it.

---

## 🔹 `color:<red>#<green>#<blue>`

Defines a custom RGB color for items like leather armor, potions, and banners.

```yaml
- color:255#105#180
```

This example creates a bright pink color.

- Each value ranges from `0` to `255`.
- Works on items using Bukkit’s `LeatherArmorMeta`, `PotionMeta`, and some banners.
- Genesis supports this via the `ColorParser` in `ItemDataReader`.

Use an [RGB color picker](https://www.rapidtables.com/web/color/RGB_Color.html) to find your desired values.

### Example Shop Item

```yaml
  pink_helmet:
    MenuItem:
      - type:LEATHER_HELMET
      - color:255#105#180
      - name: '&dPink Helmet'
    RewardType: item
    Reward:
      - - type:LEATHER_HELMET
        - amount:1
        - color:255#105#180
    PriceType: nothing
    InventoryLocation: 10
```

---

Next: [ItemData — Potions](#)
