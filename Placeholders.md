# Placeholders

Genesis supports a wide range of placeholders to dynamically insert player data, shop info, and item values into menus, lore, messages, and more.

---

## 👤 Player Placeholders

| Placeholder | Description |
|------------|-------------|
| `%player%` | Player's username. |
| `%name%` | Alias for `%player%`. |
| `%displayname%` | Player's display name (supports nickname plugins). |
| `%balance%` | Player's current money balance. |
| `%balancepoints%` | Player's current point balance. |
| `%world%` | Name of the world the player is in. |
| `%item_in_hand%` | The material name of the item in the player’s hand. |

---

## 📦 Item Placeholders

| Placeholder | Description |
|------------|-------------|
| `%itemname%` | Display name of the related menu item. |
| `%material%` | Material of the menu item (Vanilla names if LanguageUtils is used). |
| `%amount%` | Quantity of the menu item. |

---

## 🛒 Shop Context Placeholders

| Placeholder | Description |
|------------|-------------|
| `%shop%` | Internal name of the current shop. |
| `%shopdisplayname%` | Display name of the current shop. |
| `%page%` | Current page number in the shop GUI. |
| `%maxpage%` | Total number of pages in the current shop. |

---

## 💰 Shop Item Placeholders

| Placeholder | Description |
|------------|-------------|
| `%shopitemname%` | Name of the clicked shop item. |
| `%price%` | Formatted price of the item (supports lists). |
| `%reward%` | Formatted reward output of the item (supports lists). |
| `%left%` | Remaining currency or points after purchase. |
| `%input%` | Most recent input from the player (e.g. for ForceInput prompts). |

---

## 🌐 PlaceholderAPI Support

Genesis supports **PlaceholderAPI** placeholders natively. Just ensure PlaceholderAPI is installed and configured.

Example:
```yaml
name: 'Welcome, %luckperms_prefix%%player%'
```

---

## 🧮 Calculations

Genesis supports simple math expressions using `{}` brackets.

### Example:
```yaml
lore:
  - 'Price x4: {%balance%*4}'
  - 'Basic Math: {10+5-3}'
```

> You may **not** use calculations directly as `price:` or `reward:`. Use multipliers instead.

Supported operators:

- `+` addition  
- `-` subtraction  
- `*` multiplication  
- `/` division  
- `^` power

> Grouping (like `(10+2)*2`) is not supported yet.

---

## 🔣 Symbol Shortcodes

These symbols can be used anywhere in your texts:

| Code              | Symbol | Code            | Symbol |
|-------------------|--------|------------------|--------|
| `[<3]`            | ❤      | `[x]`            | ✦      |
| `[*]`             | ★      | `[%]`            | ♠      |
| `[]`              | ✹      | `[%%]`           | ♣      |
| `[o]`             | ●      | `[radioactive]`  | ☢      |
| `[v]`             | ✔      | `[peace]`        | ☮      |
| `[+]`             | ♦      | `[moon]`         | ☾      |
| `[crown]`         | ♔      | `[note]`         | ♩      |
| `[snowman]`       | ☃      | `[tools]`        | ⚒      |
| `[swords]`        | ⚔      | `[warn]`         | ⚠      |
| `[left]`          | ←      | `[right]`        | →      |
| `[up]`            | ↑      | `[down]`         | ↓      |
| `[block]`         | █      | `[and]`          | &      |
| `[colon]`         | :      | `[hashtag]`      | #      |
| `[heart]`         | ❤      | `[star]`         | ★      |
| `[circle]`        | ●      | `[snowflake]`    | ❄      |
| `[arrowup]`       | ↑      | `[arrowdown]`    | ↓      |
| `[arrowleft]`     | ←      | `[arrowright]`   | →      |
| `[warning]`       | ⚠      |                  |        |

> Use `[hashtag]` instead of `#` in lore to prevent unintentional line breaks.


---

Let me know if you’d like this page linked on the home page or want to generate other related documentation (e.g., language formatting or examples).
