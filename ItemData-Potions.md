# 🧪 ItemData — Potions

Genesis supports both vanilla-style potions and custom potion effects. Potions work on `POTION`, `SPLASH_POTION`, `LINGERING_POTION`, `TIPPED_ARROW`, and `ARROW`.

---

## 🔸 `potion:<type>#<extended>#<upgraded>`

Applies a standard Minecraft potion effect. This is similar to how the vanilla brewing system works.

```yaml
- potion:SPEED#true#false
```

- **`type`**: The potion type (e.g., `REGEN`, `STRENGTH`, `POISON`, `FIRE_RESISTANCE`)
- **`extended`**: Set to `true` to increase duration
- **`upgraded`**: Set to `true` to increase potency (level)

### Example: Speed Potion (Extended Duration)

```yaml
  speed_potion:
    MenuItem:
      - type:POTION
      - potion:SPEED#true#false
      - name: '&bSpeed Potion'
    RewardType: item
    Reward:
      - - type:POTION
        - amount:1
        - potion:SPEED#true#false
    PriceType: nothing
    InventoryLocation: 11
```

---

## 🔹 `potioneffect:<type>#<amplifier>#<duration>`

Applies a custom potion effect to the item. Works on potion-compatible items.

```yaml
- potioneffect:STRENGTH#1#600
```

- **`type`**: Potion effect type
- **`amplifier`**: 0 = level I, 1 = level II, etc.
- **`duration`**: In seconds

### Example: Strength II for 10 minutes

```yaml
  strength_potion:
    MenuItem:
      - type:SPLASH_POTION
      - potioneffect:STRENGTH#1#600
      - name: '&cStrength II Potion'
    RewardType: item
    Reward:
      - - type:SPLASH_POTION
        - amount:1
        - potioneffect:STRENGTH#1#600
    PriceType: nothing
    InventoryLocation: 12
```

Genesis uses Bukkit’s `PotionMeta` and `CustomPotionEffect` support under the hood.
