# MainShop

The `MainShop` setting defines which shop opens when a player uses `/bossshop`.

```yaml
MainShop: Menu
```

### 🧭 Behavior

When a player runs:
```plaintext
/bossshop
```

Genesis will open the shop named `Menu.yml` in your `/shops/` folder.

To change this, update the value to match a different shop filename (without `.yml`).

> Example:
> ```yaml
> MainShop: MainMenu
> ```
> Will open `shops/MainMenu.yml`
