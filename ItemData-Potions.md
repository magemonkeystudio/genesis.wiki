# 🧪 ItemData — Potions

This page covers both **base potion types** and **custom potion effects** that can be applied using ItemData. These only apply to items that can hold potion data (e.g., potions, tipped arrows, splash potions).

---

## 🔗 Reference Links

- **Base Potion Types**: [PotionType](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/potion/PotionType.html)
- **Potion Effect Types**: [PotionEffectType](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/potion/PotionEffectType.html)

---

## 🧴 `potion:<type>#<extended>#<upgraded>`

Applies a **base potion** effect. Only usable on valid potion containers.  
Example:

```yaml
- type:POTION
- potion:SPEED#true#false
```

- `SPEED` is the base potion effect.
- `extended:true` makes it last longer.
- `upgraded:true` increases its strength.
- You can’t use both `extended:true` and `upgraded:true` at the same time for most effects.

---

## 🧬 `potioneffect:<type>#<amplifier>#<duration_seconds>`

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

---

## 🧠 Notes

- Invalid potion names or combinations will silently fail.
- Use `/bs read` to analyze existing potions in-game and copy their ItemData.
- Effects like `GLOWING`, `LEVITATION`, or `BAD_OMEN` are technically valid but may not behave as expected in all items.
