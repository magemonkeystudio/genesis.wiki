## ItemData Requirements

ItemData should contain at least two attributes: the material type and the amount.

```yaml
type: STONE
amount: 10
```

---

## Troubleshooting Item Reproduction

If you're having trouble reproducing an item, you can use the following command in-game:

```bash
/shop read
```

While holding the item, this command will display how the item is configured in chat and additionally save the item data in the `plugins/Genesis/ItemDataStorage.yml` file.

## Attributes in ItemData

There are many different attributes you can use when defining items in Genesis (formerly BossShopPro).

### `type:<type>`
Defines the material of the item. You can use `type:1` or `type:stone` to set your item to stone.

- You can find a list of types [here](#).
- The setup tool auto-completes material names.

### `amount:<number>`
Defines the number of items. This attribute is straightforward.

### `durability:<number>`
The durability attribute serves different functions:
- For armor, weapons, and tools, it determines the item's damage.
- For certain materials like wool, it defines the color.

### `custommodeldata:<number>`
This attribute allows you to change the texture of an item (using a resource pack) based on the number you provide. This is useful if your server has a custom resource pack, allowing you to design items with multiple appearances.

### `name:<name>`
This sets the displayed name of the item.

- Supported placeholders and symbols: [Link](#).
- To create an empty item name, you can use color codes only, like `"name:&1"`.

### `lore:<line1#line2#line3>`
This defines the lore (description) of the item, using color codes like `&4` for DARK_RED or `&l` for BOLD. You can move to the next line using `#`.

- Supported placeholders and symbols: [Link](#).

### Lore Creation Examples
You can create lore in various ways:
```yaml
lore:
  - '&7This is a description line'
  - '&fAnother description line'
```
```yaml
lore: '&7First line#&fSecond line#&eThird line'
```
---
```yaml
- 'name:Name of item'
- 'lore1:Line 1'
- 'lore2:Line 2'
- 'lore4:Line 4'
- 'lore5:Line 5'

A) (traditional)
item:
- 'name:Name of item'
- 'lore:Line 1#Line 2##Line 4#Line 5'

B) (other)
item:
- 'name:Name of item'
- 'lore:Line 1'
- 'lore:Line 2'
- 'lore:'
- 'lore:Line 4'
- 'lore:Line 5'
```


