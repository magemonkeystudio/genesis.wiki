# ClickSpamKick

Defines click-spam prevention settings. Genesis will kick players who click too fast repeatedly.

```yaml
ClickSpamKick:
  ClickDelay: 100
  Warnings: 1
  ForgetTime: 5000
```

### ⚙️ Options

- `ClickDelay`: Delay between two shop clicks to be considered safe.
- `Warnings`: Number of violations before kick.
- `ForgetTime`: Time in ms before violations are cleared.

> This is a separate system from `ClickDelay` — it applies even to failed or invalid clicks.
