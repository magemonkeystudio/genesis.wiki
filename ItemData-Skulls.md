# 💀 ItemData — Skulls

Genesis supports both player heads and custom textured skulls using Mojang's Base64 skin texture format.

---

## 🔹 `type:PLAYER_HEAD`

All skulls must start with this type.

### Optionally on 1.12 and lower:

```yaml
- durability:3
```

---

## 🧍 `playerhead:<playername>`

Displays the head of a real Minecraft player. Texture will update if the player changes skins.

```yaml
- playerhead:Herobrine
```

### Example

```yaml
  player_skull:
    MenuItem:
      - type:PLAYER_HEAD
      - playerhead:Notch
      - name: '&fNotch''s Head'
    RewardType: item
    Reward:
      - - type:PLAYER_HEAD
        - playerhead:Notch
    PriceType: nothing
    InventoryLocation: 13
```

---

## 🖼️ `customskull:<Base64TextureString>`

Applies a static texture from Mojang's skin servers via a Base64-encoded texture URL. The texture remains fixed regardless of player changes.

```yaml
- customskull:eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6...
```

- Never truncate this string.
- You can get them at [minecraft-heads.com/custom/heads](https://minecraft-heads.com/custom/heads)
- Or by using `/bs read` on an existing skull

### Example

```yaml
  custom_skull:
    MenuItem:
      - type:PLAYER_HEAD
      - customskull: eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6...
      - name: '&f&lCustom Head'
    RewardType: item
    Reward:
      - - type:PLAYER_HEAD
        - customskull: eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6...
    PriceType: nothing
    InventoryLocation: 14
```

---

Skulls are handled in Genesis by parsing `SkullMeta` and optionally applying NBT data for Base64 texture support.
