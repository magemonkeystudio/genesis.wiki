# 🎁 Reward Types — Genesis Shop Actions

Every `shopitem` defines a `RewardType`, determining what the player receives or what action occurs when it's purchased. Most support `Reward:` as either a list or a single string, and many accept placeholder parsing.

---

## 📦 `item`

Gives the player one or more configured items.

```yaml
RewardType: item
Reward:
  - - type: DIAMOND
    - amount: 3
```

- Supports NBT, durability, lore, enchantments, skulls, etc.
- List-of-lists format is required even for one item.

---

## 💸 `money`

Deposits money via Vault.

```yaml
RewardType: money
Reward: 500
```

✅ Supports simple math like `Reward: 120 * 64` (evaluated at runtime, no placeholders).

---

## 🧠 `playercommand`

Runs commands as the player.

```yaml
RewardType: playercommand
Reward:
  - warp hub
  - me I have warped
```

✅ `%player%` and other placeholders supported.

---

## 🧾 `command`

Runs console commands.

```yaml
RewardType: command
Reward:
  - give %player% diamond 1
  - say %player% purchased something!
```

---

## 🔓 `opcommand`

Temporarily OPs the player and runs commands.

```yaml
RewardType: opcommand
Reward:
  - give %player% elytra
```

---

## 🧪 `exp`

Grants experience levels.

```yaml
RewardType: exp
Reward: 10
```

---

## 🪙 `points`

Gives points through a compatible plugin (e.g., PlayerPoints, TokenEnchant, VotingPlugin, etc.).

```yaml
RewardType: points
Reward: 750
```

---

## 🔐 `permission`

Grants permission nodes.

```yaml
RewardType: permission
Reward:
  - myplugin.special
  - essentials.fly
```

Requires Vault-compatible permission plugin.

---

## 🛍️ `shop`

Opens another shop by name.

```yaml
RewardType: shop
Reward: menu
```

---

## 📖 `page`

Switches to another page in the current shop.

```yaml
RewardType: page
Reward: next  # or previous, or a number
```

---

## ❌ `nothing`

No reward, useful for GUI buttons or placeholders.

```yaml
RewardType: nothing
```

---

## 🧙 `enchantment`

Applies an enchantment to the item in the player’s main hand.

```yaml
RewardType: enchantment
Reward: 'enchantment:UNBREAKING#3'
```

---

## 🎁 `itemall`

Fills the player’s inventory with one type of item. Requires a valid numeric `PriceType`.

```yaml
RewardType: itemall
Reward:
  - type: LOG
    - amount: 1
PriceType: money
Price: 10
```

---

## 🔚 `close`

Closes the GUI when clicked.

```yaml
RewardType: close
```

---

## 🌐 `bungeecordserver`

Transfers the player to another BungeeCord server.

```yaml
RewardType: bungeecordserver
Reward: survival
```

---

## 🌐 `bungeecordcommand`

Sends a command to the BungeeCord proxy.

```yaml
RewardType: bungeecordcommand
Reward:
  - 'alert This is a Bungee alert from %player%'
```

Requires the plugin to be installed on the proxy server.

---

## 🧮 Calculation Support

You can use math in any **numeric** reward (e.g., `money`, `points`, `exp`) like this:

```yaml
Reward: 100 * 3 + 200
```

> ❗ Placeholder variables (like `%price%`) cannot be used in calculations — raw numbers only.

---

## ✅ Summary of Supported Types

| RewardType         | Description                              |
|--------------------|------------------------------------------|
| `item`             | Gives one or more items                  |
| `money`            | Gives Vault money                        |
| `points`           | Gives plugin points                      |
| `command`          | Executes console commands                |
| `playercommand`    | Executes player commands                 |
| `opcommand`        | Executes commands as OP player           |
| `permission`       | Grants permissions                       |
| `exp`              | Gives experience levels                  |
| `shop`             | Opens another shop                       |
| `page`             | Changes page                             |
| `nothing`          | Does nothing                             |
| `enchantment`      | Adds enchant to item in hand             |
| `itemall`          | Fills inventory with repeatable item     |
| `close`            | Closes shop GUI                          |
| `bungeecordserver` | Sends to BungeeCord server               |
| `bungeecordcommand`| Executes command on Bungee proxy         |

---

Addons may register custom `RewardTypes` not listed here.
