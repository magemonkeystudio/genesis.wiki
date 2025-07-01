# 🛠️ ItemData — Special Items

This page explains how to configure **mob spawners**, **monster eggs**, **player heads**, and **custom skulls** using ItemData.

---

## 🧍 `playerhead:<name>`

Assigns a player skin to a skull. Works with `type:PLAYER_HEAD` (or `type:SKULL_ITEM` + `durability:3` in 1.12 and below).

```yaml
- type:PLAYER_HEAD
- playerhead:Herobrine
```

To give the player's own head:

```yaml
- playerhead:%player%
```

---

## 🎨 `customskull:<Base64Texture>`

Applies a custom texture to a `PLAYER_HEAD`. You can find textures at [minecraft-heads.com](https://minecraft-heads.com/custom/heads).

```yaml
- type:PLAYER_HEAD
- customskull:eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6...
```

⚠️ Works only with texture strings, not full URLs. Do **not** include "http".

---

## 🧪 `mobspawner:<mob>`

Creates a mob spawner. Requires **SilkSpawners** or **EpicSpawners**.

```yaml
- type:SPAWNER
- mobspawner:ZOMBIE
```

- For **EpicSpawners**, use your internal spawner ID.

---

## 🥚 `monsteregg:<mob>`

Gives a spawn egg for a specific mob.

```yaml
- type:MONSTER_EGG
- monsteregg:SKELETON
```

Some versions may use `SPAWN_EGG` instead. Older builds require `durability:<mob id>`.

---

## 🔍 Notes

- All of these options depend on server version or external plugins.
- Combine with `name:` and `lore:` to enhance presentation.
