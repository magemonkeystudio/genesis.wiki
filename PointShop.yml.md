# PointShop — Buy Points and Exchange Back for Money

This shop file allows players to purchase **points using money**, and optionally convert **points back into money**. It requires a compatible plugin that supports the `%balancepoints%` placeholder and point transactions.

> ⚠️ **Important:** You must have a **supported points plugin** installed for this shop to work. Examples include:
> - PlayerPoints: https://www.spigotmc.org/resources/playerpoints.80745/
> - Any plugin compatible with `%balancepoints%` and Vault (for economy integration)

---

## Shop Header

```yaml
ShopName: PointShop
DisplayName: '&1&lPointShop &a[v]'
signs:
  text: '[PointShop]'
  NeedPermissionToCreateSign: true
```

- `ShopName` must match the file name (`PointShop.yml`)
- `DisplayName` is shown at the top of the GUI
- `text` controls the label required to create a usable sign
- `NeedPermissionToCreateSign` requires `genesis.createSign` to make the sign

---

## Example Items

### Buy Points with Money

```yaml
100Points:
  MenuItem:
    - type:DIAMOND
    - amount:1
    - name:&6%reward%
    - 'lore:&cPrice: %price%'
  RewardType: POINTS
  Reward: 100
  PriceType: MONEY
  Price: 1000
  Message: '&eYou bought %reward%! Money left: &c%left%'
  ExtraPermission: ''
  InventoryLocation: 1
```

- `RewardType: POINTS` adds points to the player's balance
- `PriceType: MONEY` deducts money using Vault
- `%reward%` dynamically shows the point amount
- `%price%` shows the cost, `%left%` is the player's new balance

You can repeat this format with higher values:

```yaml
500Points:
  MenuItem:
    - type:DIAMOND
    - amount:5
    - name:&6%reward%
    - 'lore:&cPrice: %price%'
  Reward: 500
  Price: 5000
  InventoryLocation: 2

1000Points:
  MenuItem:
    - type:DIAMOND
    - amount:10
    - name:&6%reward%
    - 'lore:&cPrice: %price%'
  Reward: 1000
  Price: 10000
  InventoryLocation: 3
```

---

### Buy Money with Points

```yaml
500Money:
  MenuItem:
    - type:EMERALD
    - amount:5
    - name:&6%reward%
    - 'lore:&cPrice: %price%'
  RewardType: MONEY
  Reward: 500
  PriceType: POINTS
  Price: 100
  Message: '&eYou bought %reward%! Points left: &c%left%'
  ExtraPermission: ''
  InventoryLocation: 19
```

This section works the same way in reverse:
- Spend **points** to receive **money**
- Use `PriceType: POINTS` and `RewardType: MONEY`

Two more examples:

```yaml
1000Money:
  MenuItem:
    - type:EMERALD
    - amount:10
    - name:&6%reward%
    - 'lore:&cPrice: %price%'
  Reward: 1000
  Price: 200
  InventoryLocation: 20

5000Money:
  MenuItem:
    - type:EMERALD
    - amount:50
    - name:&6%reward%
    - 'lore:&cPrice: %price%'
  Reward: 5000
  Price: 1000
  InventoryLocation: 21
```

---

### Back Button

```yaml
Back:
  MenuItem:
    - type:REDSTONE
    - amount:1
    - name:&cBack
    - lore:&8Back to Menu
  RewardType: SHOP
  Reward: menu
  PriceType: NOTHING
  Message: '&6Leaving the PointShop...'
  ExtraPermission: ''
  InventoryLocation: 27
```

This item returns the player to the main menu by opening the `menu` shop.

