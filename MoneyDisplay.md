# MoneyDisplay

Configures how money values are displayed in shops.

```yaml
MoneyDisplay:
  Enabled: true
  List:
    - 1000000000000:12:2:%number% trillion
    - 1000000000:9:2:%number% billion
    - 1000000:6:2:%number% million
    - 1000:3:2:%number%k
    - 0:0:2:%number%
```

### 📊 Format: `<needed>:<cut>:<decimals>:<format>`

- `needed`: minimum value required to use this format
- `cut`: how many digits to chop off (e.g. `6` cuts `1,234,567` → `1.23`)
- `decimals`: rounding precision
- `format`: final display using `%number%`

The list is checked from top to bottom.
