# AutoRefreshDelay

Controls how often shops are refreshed automatically (in ticks).

```yaml
AutoRefreshDelay: 100
```

### ⏱️ Details

- 20 ticks = 1 second
- `-1`: disables auto-refresh
- Useful when shops use dynamic conditions (e.g. hunger, health, permissions) that change frequently.
