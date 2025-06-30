# ⚙️ Commands.yml

The `Commands` shop demonstrates executing server and player commands through shop items. It showcases support for permissions, world-based visibility conditions, and the use of both regular and operator-level commands.

---

## 🧾 Shop Metadata

```yaml
ShopName: Commands
DisplayName: '&2&lCommands'
signs:
  text: '[Commands]'
  NeedPermissionToCreateSign: true
```

- **ShopName**: Internal shop identifier.
- **DisplayName**: Title shown in the GUI.
- **signs.text**: Sign format to open this shop.
- **NeedPermissionToCreateSign**: Players must have permission to place a valid sign.

---

## 🧭 Shop Items

### 🧭 Warp to Spawn

```yaml
RewardType: PLAYERCOMMAND
Reward: [warp spawn]
```

Executes a basic warp command as the player.

---

### ⚔️ Warp to PvP Arena

```yaml
type: DIAMOND_SWORD
enchantment: SHARPNESS#5
itemflag: all
Reward: [warp pvp]
```

Shows how to use enchanted icons with `PLAYERCOMMAND`.

---

### ☀️ Set Time to Day (Only Visible at Night)

```yaml
RewardType: COMMAND
Reward: [time day %world%]
Condition:
  - type: worldtime
    between: 11615:24000
```

Executes a server command only when the time is night.

---

### 🌙 Set Time to Night (Only Visible at Day)

```yaml
RewardType: COMMAND
Reward: [time night %world%]
Condition:
  - type: worldtime
    between: 0:11615
```

Visible only during the day.

---

### 🪶 Enable Fly (as OP)

```yaml
RewardType: PLAYERCOMMANDOP
Reward: [fly]
```

Runs the command with elevated privileges.

---

### 🍖 Feed Player (Blocked in "survival" World)

```yaml
RewardType: PLAYERCOMMANDOP
Reward: [feed %player%]
Condition:
  - type: world
    dontmatch: survival
```

Only executable outside the `survival` world.

#### ❌ Blocked Message Variant

```yaml
RewardType: NOTHING
Message: '&cCan not be executed in the survival world.'
```

Fallback shop item shown in the same slot when the condition isn't met.

---

### 🔙 Back Button

```yaml
RewardType: SHOP
Reward: menu
```

Returns the player to the main menu.

---

[← Back to Shops](Shops)
