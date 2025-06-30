# ReloadAfterCreateShop

The `ReloadAfterCreateShop` setting controls whether Genesis automatically reloads when a new shop file is created.

```yaml
ReloadAfterCreateShop: false
```

### 🧠 Behavior

- `true`: Genesis will auto-reload all shops after creating a new one, ensuring it becomes usable right away.
- `false`: New shops require a manual reload using `/genesis reload` before they become active.

This is helpful for developers who want instant feedback during shop creation.
