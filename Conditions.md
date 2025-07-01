# 🧪 Conditions — Showing Items Conditionally in Genesis

Conditions determine if a shop item should be visible or hidden. They support logic based on player stats, placeholders, real-world time, in-game environment, and more.

---

## 📘 Basic Structure

Each `shopitem` can contain a `Condition:` list. If **all conditions are true**, the item is shown. Otherwise, it's hidden.

```yaml
Condition:
  - type: hunger
  - under: 20
```

---

## 🔀 Fallback via Shared Slot

You can define a second item with the **same `InventoryLocation`** to show if the condition is **not met**:

```yaml
23_hungry:
  Condition:
    - type: hunger
    - under: 20
  InventoryLocation: 23
  MenuItem:
    - type: COOKED_CHICKEN
    - name: '&9Hungry?'
    - lore: '&aYou seem very hungry!'
  RewardType: item
  Reward:
    - - type: COOKED_CHICKEN
      - amount: 1
  PriceType: nothing

23_full:
  InventoryLocation: 23
  MenuItem:
    - type: BARRIER
    - name: '&cYou are full'
    - lore: '&7Come back later.'
  RewardType: nothing
  PriceType: nothing
```

---

## 🧩 Supported Condition Types

Each `type:` accepts operators like `equals`, `over`, `under`, `between`, `match`, `dontmatch`. Here are the supported types:

| Type               | Purpose                                   |
|--------------------|-------------------------------------------|
| `money` / `points` | Player's currency/point balance           |
| `exp`              | Player's XP levels                        |
| `health` / `hunger`| Player stats (0–20 scale)                 |
| `placeholdernumber`| Compares number result of a placeholder   |
| `placeholdermatch` | Checks if a placeholder matches a string  |
| `group` / `permission`| Player's group or permission node     |
| `item` / `handitem`| Inventory or held item match              |
| `time`             | In-game Minecraft time (ticks)            |
| `realX`            | Real-world time (year, month, hour...)    |
| `weather`          | World weather state                       |
| `lightlevel`       | Light brightness at player’s location     |
| `locationX/Y/Z`    | Player’s exact world coordinates          |
| `world`            | Name of the current world                 |
| `serverpinging`    | External server status or player count    |

---

## 🔣 Operators

Each condition supports different comparison methods:

```yaml
- over: 10
- under: 20
- equals: 15
- between: 12:18
- match: string
- dontmatch: string
```

For `match`, you can use comma-separated values for OR logic:

```yaml
- match: vip,premium,admin
```

---

## 🪄 Placeholder Conditions

Use placeholders from PlaceholderAPI or Genesis itself.

**Numerical check:**
```yaml
- type: placeholdernumber
- '%vault_eco_balance%:over:1000'
```

**Text match:**
```yaml
- type: placeholdermatch
- '%world%:match:world,world_nether'
```

If your placeholder contains colons, use `[colon]` instead:

```yaml
- '%some[c]placeholder:equals:value'
```

---

## ⏱️ Real-World Time Support

These use the system time:

- `realyear`, `realmonth`, `realday`
- `realweekday` (Monday = 1)
- `realhour`, `realsecond`, `realmillisecond`

**Example (Friday only):**
```yaml
- type: realweekday
- equals: 5
```

---

## 🌗 Modulo Conditions (Animated Items)

Use `#%<mod>` to create animations like rotating GUI panes:

```yaml
- type: realsecond
- 'between:0:5#%45'
```

This evaluates:  
`realsecond % 45` → must be between 0 and 5

Used to build loading bars, timers, or pulsing effects.

---

## 💡 Tips

- `Condition:` can be used on both rewards and display items.
- Multiple `Condition:` lists are AND-combined — all must pass.
- To simulate OR logic, use fallback items in the same slot.
- Genesis conditions are flexible and extensible via PlaceholderAPI.

---

## ✅ Summary of Condition Types

| Category         | Types                                           |
|------------------|--------------------------------------------------|
| **Stats**        | `money`, `points`, `exp`, `health`, `hunger`     |
| **Time**         | `time`, `realweekday`, `realhour`, etc.          |
| **Player**       | `permission`, `group`, `item`, `handitem`        |
| **World**        | `locationX/Y/Z`, `lightlevel`, `weather`, `world`|
| **Placeholders** | `placeholdermatch`, `placeholdernumber`          |
| **Server**       | `serverpinging`                                  |

---

Genesis fully supports complex GUI logic via these condition types. Let us know if you'd like to see a table of compatibility between condition types and placeholder plugins.
