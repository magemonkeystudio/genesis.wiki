# 📚 ItemData — Written Books

This page covers how to configure written books using `book:` and `bookpage:` tags.

---

## 📕 `book:<title>#<author>`

Sets the book's display title and author.

```yaml
- type:WRITTEN_BOOK
- book:&lExample Book#&6ServerName
```

Supports color codes and symbols.

---

## 📄 `bookpage:<page>#<text>`

Adds content to a specific page. Each entry creates a new line.

```yaml
- bookpage:1#Welcome to the server!
- bookpage:1#&7Here are some things you should know:
- bookpage:2#&61. Respect others
- bookpage:2#&62. No griefing
```

You can repeat `bookpage:<page>#<text>` multiple times to format multi-line content.

---

## ✅ Example

```yaml
- type:WRITTEN_BOOK
- amount:1
- book:&lExample Book#&6Black_ixx
- bookpage:1#Hello World!
- bookpage:1#&0
- bookpage:1#Color Codes:
- bookpage:1#&0&11 &22 &33 &44 &55 &66 &77 &88 &99
- bookpage:2#&4&l&nRules
- bookpage:2#&0- Be kind
- bookpage:2#&0- Use /shop for purchases
```

---

## 🧠 Tips

- Written books can hold up to 100 pages.
- Use this for tutorials, rules, or immersive storytelling.
