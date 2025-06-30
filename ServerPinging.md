# ServerPinging

Lets Genesis ping external servers to display player counts or MOTD via placeholders.

```yaml
ServerPinging:
  Enabled: false
  Delay: 45
  FixConnector: false
  Timeout: 4000
  WaitTimeAfterFail: 4500
  List:
    - snapcraft:mc.snapcraft.net:25565
```

### 🌐 Placeholder Use

Use placeholders like `%players:snapcraft%` or `%motd:snapcraft%` in menus.

### ⚙️ Options

- `Delay`: Interval in ticks between pings
- `Timeout`: Max wait time in ms for a ping to respond
- `FixConnector`: Prevents switching connector type if server fails
- `WaitTimeAfterFail`: Delay before retrying a failed ping
