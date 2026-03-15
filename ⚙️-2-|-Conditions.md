# 🧪 Genesis Conditions Reference

Conditions control whether a shop item is visible to a player. If all of a shop item's conditions are met, the item appears. Otherwise, it is hidden or replaced by a different item occupying the same inventory slot.

---

## How Conditions Work

Conditions are defined as a list under the `Condition:` key for any shop item.

### AND Logic (Default)
By default, all conditions in the list must be met for the item to be displayed. If even one condition is false, the item will be hidden.

**Example:**
```yaml
Condition:
  - type: money
  - over: 1000
  - type: health
  - between: 5:15
```
In this case, the player must have **both** more than 1000 money **and** a health level between 5 and 15.

### OR Logic (for "match" types)
For conditions that use the `match` rule (like `group` or `world`), you can provide a comma-separated list of values. The condition will pass if the player matches **any one** of the values in the list.

**Example:**
```yaml
Condition:
  - type: group
  - match: admin,moderator,helper
```
Here, the player only needs to be in the `admin`, `moderator`, *or* `helper` group.

### Fallback Items
Genesis loads shop items in the order they appear in the config file. If an item's conditions are not met, the plugin will try to display the *next* item configured for the same `InventoryLocation`. This allows you to create "fallback" items.

**Example:**
```yaml
shop:
  hungry_reward:
    Condition:
      - type: hunger
      - under: 20
    RewardType: item
    Reward:
      - type: COOKED_CHICKEN
    MenuItem:
      - name: '&aYou seem hungry!'
    InventoryLocation: 23
  not_hungry_fallback:
    RewardType: nothing
    MenuItem:
      - type: BARRIER
      - name: '&cYou are not hungry.'
    InventoryLocation: 23
```
If the player's hunger is below 20, they will see the chicken. Otherwise, they will see the barrier in the same slot.

---

## Condition Type Reference

Here is a summary and detailed reference for all available condition types.

| Type | Description |
| --- | --- |
| `money`, `points` | Player’s currency/point balance |
| `exp` | Experience level |
| `health`, `hunger` | Player stats (0–20) |
| `permission` | Player has a permission node |
| `group` | Player belongs to a permission group |
| `item`, `handitem` | Inventory/hand contains item(s) |
| `enchantmentlevel` | Inventory/hand contains item(s) enchantment on specific level |
| `time` | Minecraft world time (ticks) |
| `realyear`, `realmonth`, etc. | Real-world time values |
| `weather` | Current world weather (clear/storm) |
| `lightlevel` | Player’s light exposure |
| `locationX/Y/Z` | Player’s world coordinates |
| `world` | Player’s current world name |
| `serverpinging` | Server online status or player count |
| `placeholdernumber` | Compare numeric value of a placeholder |
| `placeholdermatch` | Match string value from a placeholder |
| `placeholdercontains` | Contains a part of the value from a placeholder |

### 💰 `money` / `points`
Checks the player's currency balance.
```yaml
MoneyCheck:
  Condition:
    - type: money
    - over: 1000
  ...
```
> **Supported Rules:**
> * `over:<number>` - Player's balance is greater than the value.
> * `under:<number>` - Player's balance is less than the value.
> * `equals:<number>` - Player's balance is exactly the value.
> * `between:<min>:<max>` - Player's balance is between the two values (inclusive).

### 🧪 `exp` / ❤️ `health` / 🍗 `hunger`
Checks the player's experience level, health, or hunger.
```yaml
HealthCheck:
  Condition:
    - type: health
    - under: 10
  ...
```
> **Supported Rules:**
> * `over:<number>`
> * `under:<number>`
> * `equals:<number>`
> * `between:<min>:<max>`

### 🔐 `permission`
Checks if a player has a specific permission node.
```yaml
PermissionCheck:
  Condition:
    - type: permission
    - match: genesis.vip
  ...
```
> **Supported Rules:**
> * `match:<node>` - Player has the permission node.
> * `dontmatch:<node>` - Player does not have the permission node.

### 👤 `group`
Checks the player's permission group.
```yaml
GroupCheck:
  Condition:
    - type: group
    - match: default,premium
  ...
```
> **Supported Rules:**
> * `match:<group1,group2,...>` - Player is in at least one of the groups.
> * `dontmatch:<group1,group2,...>` - Player is not in any of the listed groups.

### 🎒 `item` / ✋ `handitem`
Checks if the player's inventory (or main hand) contains a matching item.
```yaml
HasStone:
  Condition:
    - type: item
    - match: STONE
  ...
```
> **Supported Rules:**
> * `match:<material>` - Player has an item of that material.
> * `dontmatch:<material>` - Player does not have an item of that material.

### 🧙 `enchantmentlevel`
Checks if the player's item in mainhand has the specific enchantment and level
```yaml
HasEnchantment:
  Condition:
    - type: enchantmentlevel
    - EFFICIENCY:equals:9
  ...
```
> **Supported Rules:**
> * Supports `over`, `under/below`, `equals`, `between` operators

### 🕒 `time`
Checks the current Minecraft world time (0-24000 ticks).
```yaml
TimeCheck:
  Condition:
    - type: time
    - between: 12000:18000
  ...
```
> **Supported Rules:**
> * `over:<ticks>`
> * `under:<ticks>`
> * `equals:<ticks>`
> * `between:<min_ticks>:<max_ticks>`

### 🗓️ `RealYear` / `RealMonth` / `RealWeekDay` / etc.
Checks the real-world time. `RealWeekDay` starts with Monday = 1.
```yaml
FridayOnly:
  Condition:
    - type: realweekday
    - equals: 5
  ...
```
> **Supported Rules:**
> * `over:<number>`
> * `under:<number>`
> * `equals:<number>`
> * `between:<min>:<max>`

### 💡 `lightlevel`
Checks the light level at the player's location.
```yaml
LightLevelCheck:
  Condition:
    - type: lightlevel
    - under: 8
  ...
```
> **Supported Rules:**
> * `over:<level>`
> * `under:<level>`
> * `equals:<level>`
> * `between:<min>:<max>`

### 📍 `locationX` / `locationY` / `locationZ`
Checks the player's coordinates in the world.
```yaml
HighAltitude:
  Condition:
    - type: locationY
    - over: 100
  ...
```
> **Supported Rules:**
> * `over:<coordinate>`
> * `under:<coordinate>`
> * `equals:<coordinate>`
> * `between:<min>:<max>`

### 🌐 `world`
Checks the name of the world the player is in.
```yaml
WorldSpecific:
  Condition:
    - type: world
    - match: world_nether
  ...
```
> **Supported Rules:**
> * `match:<world1,world2,...>` - Player is in one of the listed worlds.
> * `dontmatch:<world1,world2,...>` - Player is not in any of the listed worlds.

### 🌤️ `weather`
Checks the current weather in the player's world.
```yaml
ClearWeather:
  Condition:
    - type: weather
    - match: clear
  ...
```
> **Supported Rules:**
> * `match:<storm/clear>`
> * `dontmatch:<storm/clear>`

### 🌍 `serverpinging`
Checks the status of an external server configured in `config.yml`.
```yaml
ServerStatus:
  Condition:
    - type: serverpinging
    - online: true
    - over: 10
  ...
```
> **Supported Rules:**
> * `online:<true/false>` - Checks if the server is online.
> * `over:<players>` - Checks if the player count is over the value.
> * And `under`, `equals`, `between` for player count.

---

## Placeholder Conditions

These condition types allow you to check any Genesis or PlaceholderAPI placeholder.

### `placeholdernumber`
Compares a placeholder that returns a number.
```yaml
PlaceholderNumber:
  Condition:
    - type: placeholdernumber
    - '%vault_eco_balance%:over:2000'
  ...
```

### `placeholdermatch`
Compares a placeholder that returns text.
```yaml
PlaceholderMatch:
  Condition:
    - type: placeholdermatch
    - '%item_in_hand%:match:WOOD_SWORD,STONE_SWORD,DIAMOND_SWORD'
  ...
```
> **Using Colons in Placeholders**
> If your placeholder contains a colon (e.g., `%statistic:time_played%`), you must replace it with `[colon]` to prevent conflicts with the condition format. Example: `%statistic[colon]time_played%:over:10000`.

### `placeholdercontains`
Compares a placeholder that contains parts of the value that returns text.
```yaml
PlaceholderContains:
  Condition:
    - type:placeholdercontains
    - '%item_in_hand%:contains:SWORD,AXE'   # passes if item name contains "sword" or "axe"
    - '%player_name%:notcontains:bot'        # passes if player name does not contain "bot"
```

---

## Advanced Usage: Modulo for Animations

Numerical condition types support the modulo (`%`) operator, which is useful for creating animated shop items that change over time.

To use it, append `#%<divisor>` to the end of a numerical condition. For example, if you use `type: realsecond` with a modulo of `10` (`#%10`), the value checked will always be between 0 and 9, allowing you to create repeating patterns.

**Example: An animated bar of glass panes**
This creates a colored pane that moves from slot 1 to 9 every 45 seconds.
```yaml
Moving_1:
  MenuItem:
    - name:&c[*]
    - type:STAINED_GLASS_PANE:0
  RewardType: NOTHING
  InventoryLocation: 1
  Condition:
    - type:realsecond
    - 'between:0:5#%45'

Moving_2:
  MenuItem:
    - name:&c[*]
    - type:STAINED_GLASS_PANE:1
  RewardType: NOTHING
  InventoryLocation: 2
  Condition:
    - type:realsecond
    - 'between:6:10#%45'

# ...and so on for Moving_3 through Moving_9 ...
