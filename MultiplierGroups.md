# MultiplierGroups

Allows you to modify prices/rewards based on permissions.

```yaml
MultiplierGroups:
  Enabled: false
  RenewedPriceFormat: "&c&m%oldValue%&r &a%newValue%"
  List:
    - Genesis.PriceMultiplier.SpecialShopTest:money:0.1:price:test-shop:test-item
    - Genesis.PriceMultiplier.Points:points:0.75:price
    - Genesis.PriceMultiplier.Money:money:0.5:price
    - Genesis.RewardMultiplier.Money:money:2.0:reward
    - Genesis.BothMultiplier.Exp:exp:0.8
```

### 🧠 Format

```
<permission>:<type>:<multiplier>:<scope>:[shop]:[itemId]
```

- `type`: `money`, `points`, or `exp`
- `scope`: `price`, `reward`, or `both`
- `[shop]`, `[itemId]`: optional filters; support wildcards

Players can have multiple multipliers at once.
