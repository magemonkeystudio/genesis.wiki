# 🧭 BungeeCordServers.yml

This shop allows players to connect to other Minecraft servers via BungeeCord. Each menu item functions as a server selector button, redirecting players to a different target server defined in your BungeeCord proxy.

---

## 🛍️ Shop Metadata

```yaml
ShopName: BungeeCordServers
DisplayName: '&c&lBungeeCordServers'
signs:
  text: '[BungeeCordServers]'
  NeedPermissionToCreateSign: true
```

- **ShopName**: Internal name used by Genesis.
- **DisplayName**: How the shop name appears in GUI titles and signs.
- **signs**:
  - `text`: Required text to activate the shop via sign.
  - `NeedPermissionToCreateSign`: Prevents unauthorized sign creation.

---

## 🛎️ Menu Items

Each entry opens a connection to a different server using `RewardType: BUNGEECORDSERVER`. No currency is required (`PriceType: NOTHING`).

```yaml
shop:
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

  Creative:
    MenuItem:
      - type:BLUE_TERRACOTTA
      - amount:1
      - name:&aCreative
      - lore:&7Click to connect!
    RewardType: BUNGEECORDSERVER
    Reward: creative
    PriceType: NOTHING
    ExtraPermission: ''
    InventoryLocation: 3

  HungerGames:
    MenuItem:
      - type:YELLOW_TERRACOTTA
      - amount:1
      - name:&aHunger Games
      - lore:&7Click to connect!
    RewardType: BUNGEECORDSERVER
    Reward: hungergames
    PriceType: NOTHING
    ExtraPermission: ''
    InventoryLocation: 4

  Survival:
    MenuItem:
      - type:BLACK_TERRACOTTA
      - amount:1
      - name:&aSurvival
      - lore:&7Click to connect!
    RewardType: BUNGEECORDSERVER
    Reward: survival
    PriceType: NOTHING
    ExtraPermission: ''
    InventoryLocation: 5

  PvP:
    MenuItem:
      - type:RED_TERRACOTTA
      - amount:1
      - name:&aPvP
      - lore:&7Click to connect!
    RewardType: BUNGEECORDSERVER
    Reward: pvp
    PriceType: NOTHING
    ExtraPermission: ''
    InventoryLocation: 6

  Factions:
    MenuItem:
      - type:PURPLE_TERRACOTTA
      - amount:1
      - name:&aFactions
      - lore:&7Click to connect!
    RewardType: BUNGEECORDSERVER
    Reward: factions
    PriceType: NOTHING
    ExtraPermission: ''
    InventoryLocation: 7

  ZombieV:
    MenuItem:
      - type:GREEN_TERRACOTTA
      - amount:1
      - name:&aZombieV &6&ONew!
      - lore:&7Click to connect!
    RewardType: BUNGEECORDSERVER
    Reward: zombiev
    PriceType: NOTHING
    ExtraPermission: ''
    InventoryLocation: 8
```

---

## 🔌 Required BungeeCord Configuration

Each `Reward:` value must match a server ID in your BungeeCord `config.yml` file:

```yaml
servers:
  earthgame:
    address: 127.0.0.1:25565
    motd: "&aEarth Game Server"
    restricted: false

  creative:
    address: 127.0.0.1:25566
    motd: "&bCreative Server"
    restricted: false

  hungergames:
    address: 127.0.0.1:25567
    motd: "&eHunger Games Arena"
    restricted: false

  survival:
    address: 127.0.0.1:25568
    motd: "&2Survival Realm"
    restricted: false

  pvp:
    address: 127.0.0.1:25569
    motd: "&cPvP Zone"
    restricted: false

  factions:
    address: 127.0.0.1:25570
    motd: "&dFactions Warzone"
    restricted: false

  zombiev:
    address: 127.0.0.1:25571
    motd: "&aZombieV &6&ONew!"
    restricted: false
```

> 🔐 `Reward:` in the shop config must exactly match the server key under `servers:`.

---

## 🔐 Permissions

```yaml
genesis.open.command.BungeeCordServers
genesis.open.sign.BungeeCordServers
```

Use these to control access to open the shop via command or sign.

---

[← Back to Shops](Shops)
