# CheckStackSize

Controls whether Genesis enforces Minecraft’s normal item stack size limits.

```yaml
CheckStackSize: true
```

### 📦 Behavior

- `true`: Obeys vanilla stack limits (e.g., 1 for tools, 64 for blocks).
- `false`: Allows oversized stacks (e.g., 64 swords or armor pieces).

Set to `false` if you want to allow creative-style stacking via rewards.
