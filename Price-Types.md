# 💲 Price Types — Genesis Shop Costs

Every `shopitem` includes a `PriceType` that defines how a player pays for the reward. Most numeric types support simple arithmetic (like `120 * 64`) using only raw numbers — placeholders like `%price%` are allowed for display but not inside calculations.

---

## 💰 `money`

Takes Vault-based currency from the player.

```yaml
PriceType: money
Price: 800
```

- Supports calculation: `Price: 120 * 64`
- Use `%price%` in lore/messages to reflect actual cost
- Requires Vault-compatible economy plugin

---

## 🧪 `exp`

Takes experience levels from the player.

```yaml
PriceType: exp
Price: 25
```

- Displays price with `%price%`
- Works with numeric reward types like `itemall`

---

## 🪙 `points`

Takes plugin-based points.

```yaml
PriceType: points
Price: 750
```

Supported plugins include:

- PlayerPoints  
- CommandPoints  
- TokenEnchant  
- VotingPlugin  
- MySQLTokens  
- Jobs  
- Enjin  
- PointsAPI  
- Kingdoms

Multipliers automatically adjust total deductions.

---

## 📦 `item`

Charges the player using specific item(s).

**One item:**
```yaml
PriceType: item
Price:
  - - type: DIAMOND
    - amount: 5
```

**Multiple items:**
```yaml
PriceType: item
Price:
  - - type: WOOL
    - amount: 10
    - durability: 14
  - - type: WOOL
    - amount: 10
    - durability: 11
```

- You can restrict by `name:` or `lore:` to require exact matches.
- Supports NBT, skulls, enchantments, and durability.

---

## 🧺 `itemall`

Players sell all matching items from their inventory.

```yaml
PriceType: itemall
Price:
  - type: DIAMOND
RewardType: money
Reward: 60
```

- The `Price` item amount is ignored; it's always treated as "per item"
- Works only with numeric `RewardType` (e.g., `money`, `points`, `exp`)
- Useful for bulk selling items at a fixed rate

---

## ❌ `nothing`

The item is free.

```yaml
PriceType: nothing
```

Used for navigation buttons, free rewards, GUI decoration, or testing.

---

## 🔄 Calculation Support

You may use arithmetic on all numeric price types:

```yaml
PriceType: money
Price: 120 * 3 + 640
```

✅ Valid for: `money`, `points`, `exp`  
❌ Not valid with item or placeholder-based values

---

## ✅ Summary of Supported PriceTypes

| PriceType     | Description                               |
|---------------|-------------------------------------------|
| `money`       | Takes Vault-based currency                |
| `points`      | Takes plugin-defined points               |
| `exp`         | Deducts experience levels                 |
| `item`        | Takes specific item(s) from inventory     |
| `itemall`     | Sells all matching items from inventory   |
| `nothing`     | Free; no cost required                    |

---

Addons may introduce custom price types. Genesis does not currently support combined price conditions (e.g., item + money), but multi-shopitem setups can simulate this with checks.
