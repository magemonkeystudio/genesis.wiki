# SellAllPlaceholderShowFinalReward

Controls behavior of the `%reward%` placeholder in `ItemAll` price types.

```yaml
SellAllPlaceholderShowFinalReward: false
```

### 🧠 Behavior

- `true`: `%reward%` shows total reward for **all** items in inventory.
- `false`: `%reward%` shows reward per item.

Note: Enabling this will trigger inventory scans when the shop is opened, which may affect performance.
