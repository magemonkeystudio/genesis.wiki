# NumberDisplay

Defines locale and formatting for numbers (applies globally).

```yaml
NumberDisplay:
  Locale: en-us
  GroupingSize: 3
```

### 📈 Format Guide

- `Locale`: Affects decimal point/comma formatting (e.g., `en-us` = `123,456.78`, `de_DE` = `123.456,78`)
- `GroupingSize`: Digits between separators. Use `-1` to disable grouping.

Reference: [Oracle DecimalFormat Docs](https://docs.oracle.com/javase/tutorial/i18n/format/decimalFormat.html)
