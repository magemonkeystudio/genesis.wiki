## Shop Configuration
Shops can be customized in many ways, making it nearly impossible to show you all possibilities in one page. Therefore, here you will learn about the basic setup of shops on your own and what configuration options exist.

At the end, you can look up some examples of real world use cases.<br>
But first, let's review a basic shop example:
```yaml
ShopName: awesome-shop # [Required] The identifier of your shop, used for `/genesis open <identifier>`
DisplayName: '&2My awesome shop' # [Required] The displayname of your shop
InventoryFill: GRAY_STAINED_GLASS_PANE # [Optional] When configured, initially fills the gui with this item
InventorySize: 9 # [Required] How large your gui is. Can be 9,18,27,36,45,54
shop: # [Required] Initializes the shop setup
  item1: # Each item gets it's own internal identifier, following with the visual and practical configuration below
    MenuItem: # The visual item shown in the GUI
      - 'name:&6&l◆ &eFirst Item'
      - 'lore:&7This lore is a one-liner describing what this item is about'
      - amount:1
      - type:STONE
    RewardType: nothing # What reward will be given on clicking
    PriceType: nothing # What price will be taken on clicking
    Message: '' # What message will be sent to the player on clicking
    InventoryLocation: 2 # The gui-location of the inventory
    CloseShopAfterPurchase: false # Rather the shop closes after clicking
  item2:
    MenuItem:
      - 'name:&6&l2x &eSticks'
      - amount:1
      - type:DIAMOND_CHESTPLATE
      - armortrim:bolt#gold
    RewardType: ITEM # Will provide specific items on clicking
    Reward:
    - - type:stick
      - amount:2
    PriceType: MONEY # Will require money on clicking
    Price: 25
    Message: '&eYou have bought 2x sticks for 25$!'
    InventoryLocation: 3
    CloseShopAfterPurchase: false
```

Setting up the shop itself is easy since you only need the `ShopName`, `DisplayName`, `InventorySize` & the `shop`-section to work. What's being rought however is the understanding of your shop input and output. 

## Item Configuration
In the following section, you will learn about how to configure the item specifics and apply them to the `MenuItem`, `RewardType <> Reward` & `PriceType <> Price` and many more.

### MenuItem
The menu item section defines how your item will be displayed in the gui. You can highly customize it through [Item-Meta](#item-meta) related information. Each line of the menu item represents a new meta.

---

### Conditions
Conditions offer the opportunity to restrict shop usage on item-depth depending on factors that need to match before players can even interact with the items. Detail information about conditions will be provided on the respective [Conditions-Page]().

### Item-Meta
Each time you are using a `MenuItem`, `PriceType: ITEM` or `RewardType: ITEM`, those items are possible to be configured with further item-meta such as `enchantments`, `flags`, `colors` etc. Detail information about prope item-meta configuration will be provided on the respective [ItemMeta-Page]().

### PriceType & Price
Prices are the requirement that will be taken from the player in order to succeed. There are several price types available, coming along with specific configuration options:

<details>

<summary>View all price types</summary>

#### 💰 `money`

Takes Vault-based currency from the player.

```yaml
PriceType: money
Price: 800
```

- Supports calculation: `Price: 120 * 64`
- Use `%price%` in lore/messages to reflect actual cost
- Requires Vault-compatible economy plugin

---

#### 🧪 `exp`

Takes experience levels from the player.

```yaml
PriceType: exp
Price: 25
```

- Displays price with `%price%`
- Works with numeric reward types like `itemall`

---

#### 🪙 `points`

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

#### 📦 `item`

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

#### 🧺 `itemall`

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

#### ❌ `nothing`

The item is free.

```yaml
PriceType: nothing
```

Used for navigation buttons, free rewards, GUI decoration, or testing.

</details>

---

### RewardType & Reward
Rewards are the results of a shop item when all conditions are met, including the [Price](#pricetype--price) too.
There are several reward types available, coming along with specific configuration options:

<details>

<summary>View all reward types</summary>

#### 📦 `item`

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

#### 💸 `money`

Deposits money via Vault.

```yaml
RewardType: money
Reward: 500
```

✅ Supports simple math like `Reward: 120 * 64` (evaluated at runtime, no placeholders).

---

#### 🧠 `playercommand`

Runs commands as the player.

```yaml
RewardType: playercommand
Reward:
  - warp hub
  - me I have warped
```

✅ `%player%` and other placeholders supported.

---

#### 🧾 `command`

Runs console commands.

```yaml
RewardType: command
Reward:
  - give %player% diamond 1
  - say %player% purchased something!
```

---

#### 🔓 `opcommand`

Temporarily OPs the player and runs commands.

```yaml
RewardType: opcommand
Reward:
  - give %player% elytra
```

---

#### 🧪 `exp`

Grants experience levels.

```yaml
RewardType: exp
Reward: 10
```

---

#### 🪙 `points`

Gives points through a compatible plugin (e.g., PlayerPoints, TokenEnchant, VotingPlugin, etc.).

```yaml
RewardType: points
Reward: 750
```

---

#### 🔐 `permission`

Grants permission nodes.

```yaml
RewardType: permission
Reward:
  - myplugin.special
  - essentials.fly
```

Requires Vault-compatible permission plugin.

---

#### 🛍️ `shop`

Opens another shop by name.

```yaml
RewardType: shop
Reward: menu
```

---

#### 📖 `page`

Switches to another page in the current shop.

```yaml
RewardType: page
Reward: next  # or previous, or a number
```

---

#### ❌ `nothing`

No reward, useful for GUI buttons or placeholders.

```yaml
RewardType: nothing
```

---

#### 🧙 `enchantment`

Applies an enchantment to the item in the player’s main hand.

```yaml
RewardType: enchantment
Reward: 'enchantment:UNBREAKING#3'
```

---

#### 🎁 `itemall`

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

#### 🔚 `close`

Closes the GUI when clicked.

```yaml
RewardType: close
```

---

#### 🌐 `bungeecordserver`

Transfers the player to another BungeeCord server.

```yaml
RewardType: bungeecordserver
Reward: survival
```

---

#### 🌐 `bungeecordcommand`

Sends a command to the BungeeCord proxy.

```yaml
RewardType: bungeecordcommand
Reward:
  - 'alert This is a Bungee alert from %player%'
```

Requires the plugin to be installed on the proxy server.

---

</details>


