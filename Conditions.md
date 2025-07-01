# 🧪 Genesis Conditions Reference

Conditions control whether a shop item is visible. If all conditions pass, the item appears. Otherwise, it is hidden (or replaced by another item in the same slot).

---

## 📋 Summary: Supported Condition Types

| Type                 | Description                                      |
|----------------------|--------------------------------------------------|
| `money`, `points`    | Player’s currency/point balance                  |
| `exp`                | Experience level                                 |
| `health`, `hunger`   | Player stats (0–20)                              |
| `placeholdernumber`  | Compare numeric value of a placeholder           |
| `placeholdermatch`   | Match string value from a placeholder            |
| `permission`         | Player has a permission node                     |
| `group`              | Player belongs to a permission group             |
| `item`, `handitem`   | Inventory/hand contains item(s)                  |
| `time`               | Minecraft world time (ticks)                     |
| `realyear`, `realmonth`, `realweekday`, etc. | Real-world time values   |
| `weather`            | Current world weather (clear/storm)              |
| `lightlevel`         | Player’s light exposure                          |
| `locationX/Y/Z`      | Player’s world coordinates                       |
| `world`              | Player’s current world name                      |
| `serverpinging`      | Server online status or player count             |

---

## 💡 Example Format

Each example below is a complete shop item that shows **only when the condition is true**.

---

### 💰 `money`

```yaml
  MoneyCheck:
    Condition:
      - type: money
      - over: 1000
    RewardType: item
    Reward:
      - - type: GOLD_INGOT
        - amount: 3
    PriceType: nothing
    MenuItem:
      - type: GOLD_INGOT
      - name: '&aYou’re rich!'
    InventoryLocation: 10
```

---

### 📈 `points`

```yaml
  PointsCheck:
    Condition:
      - type: points
      - under: 500
    RewardType: item
    Reward:
      - - type: EMERALD
        - amount: 1
    PriceType: nothing
    MenuItem:
      - type: EMERALD
      - name: '&aBonus for low points!'
    InventoryLocation: 11
```

---

### 🧪 `exp`

```yaml
  ExpCheck:
    Condition:
      - type: exp
      - equals: 5
    RewardType: item
    Reward:
      - - type: EXPERIENCE_BOTTLE
        - amount: 5
    PriceType: nothing
    MenuItem:
      - type: EXPERIENCE_BOTTLE
      - name: '&bYou are level 5!'
    InventoryLocation: 12
```

---

### ❤️ `health`

```yaml
  HealthCheck:
    Condition:
      - type: health
      - under: 10
    RewardType: item
    Reward:
      - - type: GOLDEN_APPLE
        - amount: 1
    PriceType: nothing
    MenuItem:
      - type: GOLDEN_APPLE
      - name: '&cLow health bonus!'
    InventoryLocation: 13
```

---

### 🍗 `hunger`

```yaml
  HungerCheck:
    Condition:
      - type: hunger
      - under: 20
    RewardType: item
    Reward:
      - - type: COOKED_BEEF
        - amount: 1
    PriceType: nothing
    MenuItem:
      - type: COOKED_BEEF
      - name: '&aHungry? Have food!'
    InventoryLocation: 14
```

---

### 🔢 `placeholdernumber`

```yaml
  PlaceholderNumber:
    Condition:
      - type: placeholdernumber
      - '%vault_eco_balance%:over:2000'
    RewardType: item
    Reward:
      - - type: DIAMOND
        - amount: 2
    PriceType: nothing
    MenuItem:
      - type: DIAMOND
      - name: '&aYou have lots of money!'
    InventoryLocation: 15
```

---

### 🧾 `placeholdermatch`

```yaml
  PlaceholderMatch:
    Condition:
      - type: placeholdermatch
      - '%world%:match:world_nether,world_the_end'
    RewardType: item
    Reward:
      - - type: ENDER_PEARL
        - amount: 2
    PriceType: nothing
    MenuItem:
      - type: ENDER_PEARL
      - name: '&dNether/End reward'
    InventoryLocation: 16
```

---

### 🔐 `permission`

```yaml
  PermissionCheck:
    Condition:
      - type: permission
      - match: genesis.vip
    RewardType: item
    Reward:
      - - type: DIAMOND_BLOCK
        - amount: 1
    PriceType: nothing
    MenuItem:
      - type: DIAMOND_BLOCK
      - name: '&bVIP reward'
    InventoryLocation: 17
```

---

### 👤 `group`

```yaml
  GroupCheck:
    Condition:
      - type: group
      - match: default,premium
    RewardType: item
    Reward:
      - - type: IRON_SWORD
        - amount: 1
    PriceType: nothing
    MenuItem:
      - type: IRON_SWORD
      - name: '&7Group-based item'
    InventoryLocation: 18
```

---

### 🎒 `item`

```yaml
  HasStone:
    Condition:
      - type: item
      - match: STONE
    RewardType: item
    Reward:
      - - type: TORCH
        - amount: 16
    PriceType: nothing
    MenuItem:
      - type: TORCH
      - name: '&eYou have stone!'
    InventoryLocation: 19
```

---

### ✋ `handitem`

```yaml
  HandItemCheck:
    Condition:
      - type: handitem
      - match: IRON_PICKAXE
    RewardType: item
    Reward:
      - - type: TNT
        - amount: 2
    PriceType: nothing
    MenuItem:
      - type: TNT
      - name: '&cBoom bonus!'
    InventoryLocation: 20
```

---

### 🕒 `time`

```yaml
  TimeCheck:
    Condition:
      - type: time
      - between: 12000:18000
    RewardType: item
    Reward:
      - - type: CLOCK
        - amount: 1
    PriceType: nothing
    MenuItem:
      - type: CLOCK
      - name: '&6Afternoon bonus!'
    InventoryLocation: 21
```

---

### 🗓️ `realweekday`

```yaml
  FridayOnly:
    Condition:
      - type: realweekday
      - equals: 5
    RewardType: item
    Reward:
      - - type: CAKE
        - amount: 1
    PriceType: nothing
    MenuItem:
      - type: CAKE
      - name: '&dFriday Cake!'
    InventoryLocation: 22
```

---

### 🌤️ `weather`

```yaml
  ClearWeather:
    Condition:
      - type: weather
      - match: clear
    RewardType: item
    Reward:
      - - type: SUNFLOWER
        - amount: 1
    PriceType: nothing
    MenuItem:
      - type: SUNFLOWER
      - name: '&eClear skies reward'
    InventoryLocation: 23
```

---

### 🌐 `world`

```yaml
  WorldSpecific:
    Condition:
      - type: world
      - match: world_nether
    RewardType: item
    Reward:
      - - type: NETHER_STAR
        - amount: 1
    PriceType: nothing
    MenuItem:
      - type: NETHER_STAR
      - name: '&5Nether only!'
    InventoryLocation: 24
```

---

### 💡 `lightlevel`

```yaml
  LightLevelCheck:
    Condition:
      - type: lightlevel
      - under: 8
    RewardType: item
    Reward:
      - - type: NIGHT_VISION
        - amount: 1
    PriceType: nothing
    MenuItem:
      - type: GLASS_BOTTLE
      - name: '&8Dim Light Reward'
    InventoryLocation: 25
```

---

### 📍 `locationX/Y/Z`

```yaml
  HighAltitude:
    Condition:
      - type: locationY
      - over: 100
    RewardType: item
    Reward:
      - - type: SNOWBALL
        - amount: 8
    PriceType: nothing
    MenuItem:
      - type: SNOWBALL
      - name: '&fSky Bonus'
    InventoryLocation: 26
```

---

### 🌍 `serverpinging`

```yaml
  ServerStatus:
    Condition:
      - type: serverpinging
      - online: true
      - over: 10
    RewardType: item
    Reward:
      - - type: PAPER
        - amount: 1
    PriceType: nothing
    MenuItem:
      - type: PAPER
      - name: '&aPartner server online!'
    InventoryLocation: 27
```

---

Let me know if you’d like this added to your wiki, or want a downloadable `.md` or `.yml` version for editing.
