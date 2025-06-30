# 🌐 LilyPadServers.yml

This example shop uses `PLAYERCOMMAND` rewards to connect players to different servers via the [LilyPad](https://www.spigotmc.org/wiki/lilypad/) system. Each item runs a `server <name>` command, allowing server switching without the need for plugin-level integration.

---

## 🧾 Shop Metadata

```yaml
ShopName: LilyPadServers
DisplayName: '&c&lLilyPadServers'
signs:
  text: '[LilyPadServers]'
  NeedPermissionToCreateSign: true
```

- **DisplayName**: Header text of the GUI.
- **Sign Text**: Players can use `[LilyPadServers]` signs to open the shop.
- **NeedPermissionToCreateSign**: Requires permission to place signs.

---

## 🖱️ Server Buttons

Each item runs a `server <name>` command using `RewardType: PLAYERCOMMAND`. No price is required.

### 🌍 Earth Game

```yaml
Reward: 
  - server earthgame
```

Slot: `2`, Block: `BROWN_TERRACOTTA`

---

### 🎨 Creative

```yaml
Reward: server creative
```

Slot: `3`, Block: `BLUE_TERRACOTTA`

---

### 🏹 Hunger Games

```yaml
Reward: server hungergames
```

Slot: `4`, Block: `YELLOW_TERRACOTTA`

---

### 🌲 Survival

```yaml
Reward: server survival
```

Slot: `5`, Block: `BLACK_TERRACOTTA`

---

### ⚔ PvP

```yaml
Reward: server pvp
```

Slot: `6`, Block: `RED_TERRACOTTA`

---

### 🏰 Factions

```yaml
Reward: server factions
```

Slot: `7`, Block: `PURPLE_TERRACOTTA`

---

### 🧟 ZombieV

```yaml
Reward: server zombiev
```

Slot: `8`, Block: `GREEN_TERRACOTTA`, marked with `&6&ONew!` formatting.

---

## 📝 Notes

- These buttons assume players have permissions to run the `server` command via LilyPad.
- This format does **not** require `RewardType: BUNGEECORDSERVER` since the switching is handled by a command.
- All items use `PriceType: NOTHING`, making access free.

[← Back to Shops](Shops)
