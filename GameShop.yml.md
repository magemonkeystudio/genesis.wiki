# 🎮 GameShop.yml

The `GameShop` provides a large and dynamic GUI shop for purchasing themed weapons, bows, and potions using experience or items. It demonstrates features like custom sounds, potion effects, conditional enchantments, and unique formatting.

---

## 🧾 Shop Metadata

```yaml
ShopName: GameShop
DisplayName: '&2&lGameShop'
Command: gameshop
Sound:
  Shop:
    Open: ENTITY_WITHER_SPAWN:1:1
    ChangeShop: ENTITY_WITHER_SPAWN:1:1
signs:
  text: '[GameShop]'
  NeedPermissionToCreateSign: true
```

- **Command**: `/gameshop` opens this shop.
- **Sound**: Custom sounds on shop open and page change.
- **signs.text**: Can be opened via `[GameShop]` sign.
- **NeedPermissionToCreateSign**: Players need permission to place valid signs.

---

## 🗡️ Weapons

Each item uses `%rewarditem_1%` to preview the reward visually.

- **sword_wood → sword_diamond**: Range of swords from basic to enchanted.
- **weapon_cookie**: A knockback-heavy novelty weapon.
- **weapon_axe**: Requires permission `Permission.VIP`.

---

## 📚 Enchantment Item

```yaml
RewardType: ENCHANTMENT
Reward: SHARPNESS#4
Condition:
  - type: placeholdermatch
    - '%item_in_hand%:match:WOOD_SWORD,STONE_SWORD,IRON_SWORD,GOLD_SWORD,DIAMOND_SWORD'
```

- Only applies if the player is holding a valid sword.
- A fallback "blocked" item is shown if the condition isn't met.

---

## 🏹 Bows

- **bow_low → bow_ranger**: Increasing price and power, with associated arrows.
- Bows demonstrate stacked item rewards and lore formatting.

---

## 🧪 Potions

- **potion_ninja** → **potion_luck**: Showcase effects, custom names, and brewing mechanics.
- Some use `potioneffect`, others use vanilla `potion:` tag.
- **potion_ghost** includes a custom sound.
- Multiple price types: `ITEM`, `POINTS`.

---

## 🔙 Back Button

```yaml
RewardType: SHOP
Reward: menu
Message: '&6Leaving the GameShop...'
```

Navigates the player back to the main menu.

---

[← Back to Shops](Shops)
