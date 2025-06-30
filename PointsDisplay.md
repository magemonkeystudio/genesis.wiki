# PointsDisplay

Controls how point balances are shown.

```yaml
PointsDisplay:
  Enabled: false
  List:
    - 1000000:6:2:%number% million
    - 1000:3:2:%number%k
    - 0:0:0:%number%
```

### 📊 Same format as `MoneyDisplay`

Points don't have decimals by default, but the structure is identical.
