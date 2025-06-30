# 🧠 Skulls.yml — Genesis Custom Skull Shop Configuration

The `Skulls.yml` file defines a menu of decorative and utility skulls (PLAYER\_HEAD items) for players to browse and acquire. This shop supports both predefined heads and custom texture inputs.

## 📑 Example: Custom Skull Input

This example demonstrates how to configure a shop item that allows players to input a custom skull texture. Useful for dynamic player-generated heads.

```yaml
  skull_custom:
    MenuItem:
      - type:PLAYER_HEAD
      - name: '&f&lCustom Skull Texture'
      - customskull: eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvOWQ5Y2M1OGFkMjVhMWFiMTZkMzZiYjVkNmQ0OTNjOGY1ODk4YzJiZjMwMmI2NGUzMjU5MjFjNDFjMzU4NjcifX19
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
      &7Please enter the code of a custom skull texture. You can find texture codes here: &6https://minecraft-heads.com/custom/heads
      &7Tip: The texture code usually starts with &6ey &7and can be found within the textboxes when you select a head.
      &7An example is shown here: &6https://i.gyazo.com/15f959cd994247a629720d9de052db78.png&7.
      &7You might need to re-click the custom skull button if you take too much time searching textures.
```

---

## ✍️ Shop Metadata

```yaml
ShopName: Skulls
DisplayName: '&e&lSkulls'
Command: skulls
signs:
  text: '[Skulls]'
  NeedPermissionToCreateSign: false
```

* **ShopName**: Internal name used by the plugin.
* **DisplayName**: Title shown in the GUI.
* **Command**: Command used to open the shop (`/skulls`).
* **signs**: Optional integration with signs to open the menu.

---

## 🖊️ Item Format

Each entry under `shop:` defines a button in the GUI, where players can click to receive an item.

### Basic Structure

```yaml
  item_key:
    MenuItem:
      - <item properties>
    RewardType: item | shop | command | etc.
    Reward:
      - <reward lines>
    PriceType: <cost type>
    Message: <message>
    ExtraPermission: <permission>
    InventoryLocation: <slot index>
```

---

## 🍽️ Shop Item Examples

These entries use specific Base64 texture strings to apply known textures.

### Hamburger Head

```yaml
  skull_hamburger:
    MenuItem:
      - %rewarditem_1%
      - lore: '&8Click to get it'
    RewardType: item
    Reward:
      - - type:PLAYER_HEAD
        - customskull: eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvYTZlZjFjMjVmNTE2ZjJlN2Q2Zjc2Njc0MjBlMzNhZGNmM2NkZjkzOGNiMzdmOWE0MWE4YjM1ODY5ZjU2OWIifX19
        - name: '&f&lHamburger'
    PriceType: NOTHING
    Message: ''
    ExtraPermission: ''
    InventoryLocation: 1
```

### Arrow Buttons, Blocks, Mobs, and More

You can configure arrows, UI elements, terrain blocks, logs, ores, and decorative icons using the same format:

```yaml
  skull_arrow_left:
    MenuItem:
      - %rewarditem_1%
      - lore: '&8Click to get it'
    RewardType: item
    Reward:
      - - type:PLAYER_HEAD
        - customskull: eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvNzM3NjQ4YWU3YTU2NGE1Mjg3NzkyYjA1ZmFjNzljNmI2YmQ0N2Y2MTZhNTU5Y2U4YjU0M2U2OTQ3MjM1YmNlIn19fQ==
        - name: '&f&lArrow left'
    PriceType: NOTHING
    InventoryLocation: 5
```

Add more entries such as `skull_grass`, `skull_stone`, `skull_chest`, etc., adjusting `InventoryLocation` for positioning.

---

## ⏹️ Back Button

Use this to link back to a parent menu.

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
    InventoryLocation: 27
```

---

## 💡 Tips

* `%rewarditem_1%` auto-uses the item in the first reward slot.
* `InventoryLocation` determines where in the GUI the item appears (0–53).
* Base64 values must be from a trusted source like [[minecraft-heads.com](https://minecraft-heads.com/)](https://minecraft-heads.com).
* If you omit a `PriceType`, it's free. Add points, economy, or item cost types if needed.

---

Let us know if you'd like to include sorting, pagination, conditions, or dynamic placeholders!