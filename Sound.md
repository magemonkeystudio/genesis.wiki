# Sound

Defines sounds played when interacting with shop items and menus.

```yaml
Sound:
  Shopitem:
    Click: 'UI_BUTTON_CLICK:1:1'
    Purchase: 'ENTITY_PLAYER_LEVELUP:1:1.8'
    NoPermission: 'ENTITY_BLAZE_DEATH:1:1'
    NotEnoughMoney: 'ENTITY_SHULKER_HURT:1:0.8'
  Shop:
    ChangePage: 'UI_BUTTON_CLICK:0.2:1'
    ChangeShop: 'BLOCK_CHEST_OPEN:0.2:1'
    Open: 'ENTITY_ELDER_GUARDIAN_CURSE:1:1.8'
    Close: ''
```

### 🔊 Format

```
<sound>:<volume>:<pitch>
```

- Use [Spigot's Sound Enum](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Sound.html)
- Leave empty (`''`) to disable a sound
- Item/Shop sounds can be overridden per shop or shop item
