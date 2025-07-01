# 🗓️ WeekShop.yml — Dynamic Weekly Shop Configuration

The `WeekShop.yml` file defines a shop that dynamically changes available items based on the current **real-world day of the week**. This setup uses `%shopitemname%`, `%material%`, `%price%`, and `%reward%` placeholders, as well as `realweekday` and `realsecond` conditions for advanced functionality.

---

## 🧾 Shop Metadata

```yaml
ShopName: WeekShop
DisplayName: '&1&lWeek Shop'
signs:
  text: '[WeekShop]'
  NeedPermissionToCreateSign: true
Command: weekshop
```

- **ShopName**: Internal ID.
- **DisplayName**: Title shown in the GUI.
- **Command**: Opens the shop via `/weekshop`.
- **signs**: Optional sign to open this menu, requiring permission.

---

## 📅 Weekday Items

Each day of the week has its own special offer. These buttons are only visible on their respective days using the `realweekday` condition.

### Example — Monday

```yaml
Monday:
  MenuItem:
    - '%rewarditem_1%'
    - name: &6%shopitemname%
    - lore1: &6%shopitemname% &7is %material% day.
    - lore2: &7Click to purchase cheap %material%.
    - 'lore3:'
    - 'lore4: '
    - 'lore5: &cPrice: %price%.'
    - 'lore6: &2Receive: %reward%.'
  RewardType: ITEM
  Reward:
    - - type: COBBLESTONE
      - amount: 64
  PriceType: MONEY
  Price: 800.0
  Message: '&7Purchased the &7%shopitemname% &7item.'
  ExtraPermission: ''
  InventoryLocation: 11
  Condition:
    - type: realweekday
      - equals: 1
```

Repeat structure is used for:

- **Tuesday**: 64 LOG — `$1100` — `realweekday: 2`
- **Wednesday**: 16 IRON_INGOT — `$1000` — `realweekday: 3`
- **Thursday**: 16 GRILLED_PORK — `$700` — `realweekday: 4`
- **Friday**: 64 DIRT — `$300` — `realweekday: 5`
- **Saturday**: 64 REDSTONE — `$1500` — `realweekday: 6`
- **Sunday**: 8 OBSIDIAN — `$2000` — `realweekday: 7`

---

## 🚫 Blocked Days

On days when an item is not available, a colored glass pane is shown instead. These entries **have no conditions** — they always appear unless hidden by a real condition.

```yaml
Monday_blocked:
  MenuItem:
    - name: '&cNot available.'
    - type: BLUE_STAINED_GLASS_PANE
  RewardType: NOTHING
  PriceType: NOTHING
  Message: ''
  ExtraPermission: ''
  InventoryLocation: 11
```

Repeat for all other days with `*_blocked` and different colors to make each day visually distinct.

---

## ⏱️ Animated Pane Row

This shop also contains an animated row of colored glass panes, which move every few seconds using the `realsecond` condition. They are purely decorative and do not offer rewards.

```yaml
Moving_1:
  MenuItem:
    - name: '&c[*]'
    - type: BLUE_STAINED_GLASS_PANE
  RewardType: NOTHING
  PriceType: NOTHING
  InventoryLocation: 1
  Condition:
    - type: realsecond
      - 'between:0-5#%45'
```

Each moving pane rotates into view on a 5-second window:

- `Moving_2`: GREEN — `6-10`
- `Moving_3`: YELLOW — `11-15`
- ...
- `Moving_9`: BROWN — `41-45`

This creates a shifting highlight bar across slots 1–9.

---

## 💡 Tips

- `%rewarditem_1%` dynamically matches the actual reward item.
- `%shopitemname%`, `%price%`, `%reward%`, and `%material%` are automatically replaced based on context.
- `realweekday` uses values `1`–`7` (Monday → Sunday).
- Use `InventoryLocation` to control where buttons appear.
- This setup provides limited-time offers and enhances engagement by rewarding daily logins.

---

Need to add pagination, shop switching, or click cooldowns? Ask for advanced examples!
