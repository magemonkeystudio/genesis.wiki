# 🧭 BungeeCordServers.yml

This shop provides teleport buttons to various Minecraft servers using **BungeeCord integration**. It showcases how to set up a teleport hub that connects players to different sub-servers without requiring any price or item exchange.

---

## 🔖 Metadata

```yaml
ShopName: BungeeCordServers
DisplayName: '&c&lBungeeCordServers'
signs:
  text: '[BungeeCordServers]'
  NeedPermissionToCreateSign: true
```

- **ShopName**: The internal name of the shop file.
- **DisplayName**: How the shop appears in GUIs or titles.
- **signs**:
  - `text`: What must be written on a sign to open this shop.
  - `NeedPermissionToCreateSign`: Whether a permission is required to place signs that open this shop.

---

## 📌 Shop Items

Each button connects the player to a different BungeeCord server when clicked.

| Slot | Server Name | Block | RewardType | Reward (Server) |
|------|-------------|--------|------------|-----------------|
| 2    | Earth Game  | BROWN_TERRACOTTA | `BUNGEECORDSERVER` | `earthgame` |
| 3    | Creative    | BLUE_TERRACOTTA  | `BUNGEECORDSERVER` | `creative` |
| 4    | Hunger Games | YELLOW_TERRACOTTA | `BUNGEECORDSERVER` | `hungergames` |
| 5    | Survival    | BLACK_TERRACOTTA | `BUNGEECORDSERVER` | `survival` |
| 6    | PvP         | RED_TERRACOTTA   | `BUNGEECORDSERVER` | `pvp` |
| 7    | Factions    | PURPLE_TERRACOTTA | `BUNGEECORDSERVER` | `factions` |
| 8    | ZombieV     | GREEN_TERRACOTTA | `BUNGEECORDSERVER` | `zombiev` |

---

### 🧩 Sample Entry Breakdown

```yaml
EarthGame:
  MenuItem:
    - type:BROWN_TERRACOTTA
    - amount:1
    - name:&aEarth Game
    - lore:&7Click to connect!
    - durability:3
  RewardType: BUNGEECORDSERVER
  Reward: earthgame
  PriceType: NOTHING
  ExtraPermission: ''
  InventoryLocation: 2
```

- **MenuItem**: Sets item icon, name, and lore.
- **RewardType**: `BUNGEECORDSERVER` opens a connection to another server.
- **Reward**: The server identifier.
- **PriceType**: `NOTHING`, so no cost to use this item.
- **InventoryLocation**: Slot position in the GUI.

---

## ✅ Use Case

Create server selector menus that:
- Require no currency or conditions.
- Provide a polished hub-like experience.
- Work with signs or command-based opening.

> 🛠 Make sure your BungeeCord setup is correctly configured for server teleportation.

```yaml
# In config.yml
ServerPinging:
  Enabled: true
  List:
    - earthgame:127.0.0.1:25565
    - creative:127.0.0.1:25566
```

---
```yaml
Permission to use signs:
genesis.open.sign.BungeeCordServers
```
```yaml
Permission to open via command:
genesis.open.command.BungeeCordServers
```

Return to **[Shops](Shops)**.
