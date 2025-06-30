# Menu — Main Navigation Shop

This page documents the `Menu.yml` shop, which acts as a central hub to link to other shops. It features decorative filler items, a player stats display, and menu buttons that open other shops.

---

## Shop Header

```yaml
ShopName: Menu
DisplayName: '&4&l&nBoss&1&l&nShop&0 &0&lMenu'
signs:
  text: '[Menu]'
  NeedPermissionToCreateSign: true
```

- **ShopName**: Must match the file name (`Menu.yml`)
- **DisplayName**: The shop name shown at the top of the GUI
- **signs.text**: Text that must be placed on a sign to open this shop
- **NeedPermissionToCreateSign**: If true, players must have the permission to create a sign for this shop

---

## Decorative GUI Fillers

Used to format the layout visually — these slots have no functionality.

```yaml
glass1:
  MenuItem:
    - name:&2&l[radioactive]
    - amount:1
    - type:RED_STAINED_GLASS_PANE
  RewardType: NOTHING
  PriceType: NOTHING
  InventoryLocation: 1
```

- You can repeat this with different colors/types and slot positions.
- These use `RewardType: NOTHING` and `PriceType: NOTHING` to make them unclickable.

---

## Player Stats Display

Displays live player balance and points.

```yaml
playerstats:
  MenuItem:
    - 'lore:&2Money: %balance%#&9Points: %balancepoints%'
    - name:&6[tools] &c&l%displayname% &6[tools]
    - amount:1
    - type:PLAYER_HEAD
    - playerhead:%name%
  RewardType: NOTHING
  PriceType: NOTHING
  InventoryLocation: 14
```

- `%balance%` and `%balancepoints%`: Shows money and point values
- `%displayname%`: Displays the player's formatted name
- `playerhead:%name%`: Automatically uses the player's own head

---

## Linking to Other Shops

Menu buttons that link to other shop files via `RewardType: SHOP`.

```yaml
gameshopmenu:
  MenuItem:
    - lore:&8The true and only &4&lGameShop&8!
    - name:&4&l&nGameShop&0
    - amount:1
    - type:TNT
  RewardType: SHOP
  Reward: gameshop
  PriceType: NOTHING
  Message: ''
  ExtraPermission: ''
  InventoryLocation: 30
```

Repeat this pattern for any other shop you want to open from the menu:
- `Reward: <shop_file_name_without_extension>`

---

## Linking to a Skull Shop with Custom Skin

```yaml
skullsmenu:
  MenuItem:
    - lore:&8Here you can get Skulls
    - name:&e&lSkulls
    - type:PLAYER_HEAD
    - customskull:eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvYjFkZDRmZTRhNDI5YWJkNjY1ZGZkYjNlMjEzMjFkNmVmYTZhNmI1ZTdiOTU2ZGI5YzVkNTljOWVmYWIyNSJ9fX0=
  RewardType: SHOP
  Reward: skulls
  PriceType: NOTHING
  Message: ''
  ExtraPermission: ''
  InventoryLocation: 42
```

- Use `customskull:` to assign a specific skin.
- You can find custom skull base64 values here: [https://minecraft-heads.com](https://minecraft-heads.com)

---
