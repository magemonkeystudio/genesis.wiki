# 📖 HugeShop.yml

The `HugeShop` example demonstrates pagination in Genesis. It features multiple shop items spread across several pages and includes complex features like written books and customized lore.

---

## 🧾 Shop Metadata

```yaml
ShopName: HugeShop
DisplayName: '&l&nPages demonstration'
signs:
  text: '[hugeshop]'
  NeedPermissionToCreateSign: true
```

- **DisplayName**: Displayed at the top of the GUI.
- **Sign**: Can be opened via `[hugeshop]` sign.
- **NeedPermissionToCreateSign**: Requires permission to place the sign.

---

## 📚 Book Example

```yaml
RewardType: ITEM
Reward:
  - - type:WRITTEN_BOOK
    - amount:1
    - 'book:&lExample Book#&6Black_ixx'
    - bookpage:1#...
```

- Gives players a written book with a styled title, author, and multiple pages.
- Demonstrates color codes, formatting codes, and instructions.

**Message:** `&7You just got an example book for free!`  
**InventoryLocation:** `1`

---

## 🧱 Additional Items

### 🪨 stone2

- **MenuItem:** Cobblestone with custom name and lore.
- **Price:** 1000 Money
- **Reward:** Personalized cobblestone named after the player.
- **InventoryLocation:** `46`

### 🪨 stone3

- **MenuItem:** Sandstone with similar setup as above.
- **Price:** 1000 Money
- **InventoryLocation:** `91` (forces item to appear on a new page due to high slot number)

---

## 🔄 Pagination

Genesis automatically splits shops into pages when item slots exceed the configured maximum (usually 54).

Use layout controls (see `pagelayout.yml`) to add "Previous", "Next", or "Menu" buttons for navigation.

---

[← Back to Shops](Shops)
