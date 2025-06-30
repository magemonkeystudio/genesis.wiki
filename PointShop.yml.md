# PointShop — Convert Between Points and Money

This shop allows players to purchase points using money, or convert points back into money. The currency system supports both types using `RewardType` and `PriceType`.

---

## Shop Header

```yaml
ShopName: PointShop
DisplayName: '&1&lPointShop &a[v]'
signs:
  text: '[PointShop]'
  NeedPermissionToCreateSign: true
```

- **ShopName**: Must match the filename (`PointShop.yml`)
- **DisplayName**: Shown at the top of the GUI
- **text**: The sign format used to open the shop
- **NeedPermissionToCreateSign**: Requires `genesis.createsign` to place a sign

---

## Exchange: Buy Points With Money

Each entry below lets the player spend a certain amount of **money** to receive **points**.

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

- **RewardType: POINTS** — Player receives points.
- **PriceType: MONEY** — Cost is in in-game money.
- **%reward%** and **%price%** placeholders dynamically show item values.
- **Message** uses **%left%** to show remaining balance.

This format repeats for:
- `500Points`: 500 points for $5000
- `1000Points`: 1000 points for $10000

---

## Exchange: Buy Money With Points

These let the player spend **points** to receive **money**.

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

- **RewardType: MONEY** — Player receives money.
- **PriceType: POINTS** — Cost is in points.

Also available:
- `1000Money`: 1000 money for 200 points
- `5000Money`: 5000 money for 1000 points

---

## Back Button

Returns the player to the main menu.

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

---
```
