# 🧠 Skulls.yml — Custom Skull Shop

The `Skulls.yml` file defines a GUI-based shop menu where players can obtain decorative and themed PLAYER_HEAD items with custom textures.

---

## 🧾 Shop Header

```yaml
ShopName: Skulls
DisplayName: '&e&lSkulls'
Command: skulls
signs:
  text: '[Skulls]'
  NeedPermissionToCreateSign: false
```

- `ShopName`: Internal ID of the shop.
- `DisplayName`: Title shown at the top of the GUI.
- `Command`: Opens the shop via `/skulls`.
- `signs`: Optional sign shortcut to access the menu.

---

## 🎨 Menu Items

Each entry represents a skull with a specific texture.

### 🧠 Custom Texture Input Example

```yaml
skull_custom:
  MenuItem:
    - type:PLAYER_HEAD
    - name: '&f&lCustom Skull Texture'
    - customskull: eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6...
    - lore: '&8Click to generate a custom skull'
  RewardType: item
  Reward:
    - - type:PLAYER_HEAD
      - customskull: '%input%'
  PriceType: NOTHING
  Message: ''
  ExtraPermission: ''
  InventoryLocation: 1
  ForceInput: text
  ForceInputMessage: |
    &7Please enter the code of a custom skull texture. You can find texture codes here: &6https://minecraft-heads.com/custom/heads&8.
    &7Tip: The texture code usually starts with &6ey &7and can be found within the textboxes when you select a head.
    &7An example is shown here: &6https://i.gyazo.com/15f959cd994247a629720d9de052db78.png&7.
    &7You might need to re-click the custom skull button if you take too much time searching textures.
```

---

### 🍔 Predefined Skulls

Use `customskull:` with a Base64 texture. Here's a few examples:

#### Hamburger

```yaml
skull_hamburger:
  MenuItem:
    - '%rewarditem_1%'
    - lore: '&8Click to get it'
  RewardType: item
  Reward:
    - - type:PLAYER_HEAD
      - customskull: eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6...
      - name: '&f&lHamburger'
  PriceType: NOTHING
  Message: ''
  ExtraPermission: ''
  InventoryLocation: 1
```

#### Grass Block

```yaml
skull_grass:
  MenuItem:
    - '%rewarditem_1%'
    - lore: '&8Click to get it'
  RewardType: item
  Reward:
    - - type:PLAYER_HEAD
      - customskull: eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6...
      - name: '&f&lGrass'
  PriceType: NOTHING
  Message: ''
  ExtraPermission: ''
  InventoryLocation: 2
```

📝 Continue adding other skulls using the same format (Stone, Chest, Arrows, Cactus, Logs, Ores, etc.).

---

## 🔙 Back Button Example

```yaml
Back:
  MenuItem:
    - type:REDSTONE
    - amount:1
    - name: '&cBack'
    - lore: '&8Back to Menu'
  RewardType: SHOP
  Reward: menu
  PriceType: NOTHING
  Message: '&6Leaving the Skulls menu...'
  ExtraPermission: ''
  InventoryLocation: 27
```

---

## 💡 Tips

- `%rewarditem_1%` dynamically uses the item defined in the reward.
- Use `InventoryLocation` to place items exactly in the GUI.
- The skull texture string (`customskull`) must be valid Base64 from a site like [minecraft-heads.com](https://minecraft-heads.com).

---

Want help formatting the remaining skulls? Just say the word.
