# 🛒 BuyShop.yml

The `BuyShop` is a comprehensive example showcasing many reward and pricing mechanisms in Genesis. Players can buy or sell items, use EXP or points, unlock perks with conditions, and interact with complex multi-click behavior.

---

## 🔖 Shop Metadata

```yaml
ShopName: BuyShop
DisplayName: '&9&lBuyShop'
Command: buyshop
signs:
  text: '[BuyShop]'
  NeedPermissionToCreateSign: true
```

- **ShopName**: Internal identifier.
- **DisplayName**: Title shown in the GUI.
- **Command**: Optional shortcut to open the shop via `/shop buyshop`.
- **signs.text**: Required sign format to trigger this shop.
- **NeedPermissionToCreateSign**: Prevents unauthorized players from creating shop signs.

---

## 🧾 Notable Entries

Here are highlights of different shop item configurations used in this example shop:

### 🧶 Wool – Multi-item reward

```yaml
RewardType: ITEM
Reward:
  - - amount:10
    - type:RED_WOOL
  - - amount:10
    - type:BLUE_WOOL
  - - amount:10
    - type:YELLOW_WOOL
  - - amount:10
    - type:GREEN_WOOL
PriceType: MONEY
Price: 400.0
```

Provides 40 wool blocks in 4 colors for 400 money.

---

### 💎 Diamonds – Buy & Sell

```yaml
PriceType: MONEY
Price: 5000
RewardType: ITEM
Reward: [...]
RewardType_right: MONEY
Reward_right: 2500
PriceType_right: ITEM
Price_right: [...]
```

Supports **left-click to buy** and **right-click to sell** with distinct values.

---

### 🛡️ ShadowArmor – Enchanted & colored item

```yaml
Reward:
  - - type:LEATHER_CHESTPLATE
    - amount:1
    - name:&5ShadowArmor
    - color:110#10#140
    - enchantment:PROTECTION#10
Price: 1500
```

Demonstrates item customization using color and enchantments.

---

### 🍎 GodApple – Uses `%shopitemname%` placeholder

```yaml
Reward:
  - - type:ENCHANTED_GOLDEN_APPLE
    - amount:1
Price: 10000
```

This item dynamically uses the shop item’s name in the GUI display.

---

### 📚 EnchantUnbreaking – Adds enchantment to held item

```yaml
RewardType: ENCHANTMENT
Reward: UNBREAKING#3
PriceType: EXP
Price: 25
ExtraPermission: Permission.Vip
```

This requires the player to have a specific permission and enough XP levels.

---

### ⚔️ BossSword – Item with lore, enchantments, and sound

```yaml
Reward:
  - - type:DIAMOND_SWORD
    - name:&cBossSword
    - lore:&8&o%player%'s Sword
    - enchantment:SHARPNESS#5
    - enchantment:FIRE_ASPECT#2
PriceType: POINTS
Price: 2000
Sound:
  Shopitem:
    Purchase: ENTITY_WITHER_DEATH:1:1.0
```

Includes lore with a placeholder, two enchantments, and custom sounds.

---

### 🍖 Food – Conditional visibility

```yaml
Condition:
  - type: hunger
    - under: 20
```

Item only appears when the player's hunger is not full.

`Food_blockade` uses the same slot with `RewardType: NOTHING` as a fallback.

---

### 🕯️ Complex – Multiple click types

```yaml
RewardType: ITEM
RewardType_right: MONEY
RewardType_middle: MONEY
```

Supports:
- **Left-click**: Buy normally
- **Right-click**: Sell items
- **Middle-click**: Sell all of an item

---

### 🌲 VeryComplex – Shift click support

```yaml
RewardType_shift_left: ITEMALL
RewardType_shift_right: MONEY
```

Handles:
- **Shift left-click**: Buy all logs with money
- **Shift right-click**: Sell all logs for money

---

### 🔙 Back – Returns to another shop

```yaml
RewardType: SHOP
Reward: menu
```

Links back to the `menu` shop.

---

## 🔐 Permissions

```yaml
genesis.open.command.BuyShop
genesis.open.sign.BuyShop
```

Required for access via command or sign.

---

[← Back to Shops](Shops)
