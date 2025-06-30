# PlayerCommandsSecret — Targeted Player Command Shop

This shop lets admins or privileged players run commands on a selected target player. **It must only be accessed through a menu that uses `ForceInput: PLAYER`**, or the `%input%` placeholder won't work.

> ⚠️ **Important:** Do not give players direct permission to open this shop. It only works correctly when accessed through another shop that forces input.

---

## Shop Header

```yaml
ShopName: PlayerCommandsSecret
DisplayName: '&6&l%input% &0&lCommands'
```

- **ShopName**: Must match the filename (`PlayerCommandsSecret.yml`)
- **DisplayName**: `%input%` is replaced by the selected player name

---

## Reselecting the Target

```yaml
reselecttarget:
  MenuItem:
    - name:&f&lSelect other player
    - lore:&8Click to select an other player.
    - amount:1
    - type:PLAYER_HEAD
  RewardType: SHOP
  ForceInput: PLAYER
  ForceInputMessage: '&8Enter the name of a player you want to select.'
  Reward: PlayerCommandsSecret
  PriceType: NOTHING
  Message: ''
  ExtraPermission: ''
  InventoryLocation: 1
```

- This allows users to select a different target player without exiting the shop.
- `ForceInput: PLAYER` re-prompts the user to input a player name.
- `Reward: PlayerCommandsSecret` reloads the same shop with the new input.

---

## Example Player Commands

These run server-side commands with `%input%` replaced by the selected player’s name.

### Change Gamemode

```yaml
gamemode:
  MenuItem:
    - name:&f&lAdventure mode
    - lore:&8Set the gamemode of &l&6%input% &8to adventure mode.
    - amount:1
    - type:TORCH
  RewardType: PLAYERCOMMAND
  Reward:
    - 'gamemode 2 %input%'
  PriceType: NOTHING
  Message: ''
  ExtraPermission: ''
  InventoryLocation: 2
```

### Send a Test Message

```yaml
msgtest:
  MenuItem:
    - name:&f&lTest message
    - lore:&8Send &l&6%input% &8a test message.
    - amount:1
    - type:PAPER
  RewardType: PLAYERCOMMAND
  Reward:
    - 'msg %input% this is a test'
  PriceType: NOTHING
  Message: ''
  ExtraPermission: ''
  InventoryLocation: 3
```

### Kick the Player

```yaml
kick:
  MenuItem:
    - name:&f&lKick
    - lore:&8Kick &l&6%input% &8from the server.
    - amount:1
    - type:DIAMOND_SWORD
    - itemflag:all
  RewardType: PLAYERCOMMAND
  Reward:
    - 'kick %input%'
  PriceType: NOTHING
  Message: ''
  ExtraPermission: ''
  InventoryLocation: 4
```

---

## How to Access This Shop

You must use `ForceInput: PLAYER` in another shop to select a target. Example:

```yaml
playercommandsmenu:
  MenuItem:
    - name:&e&lPlayer Commands
    - lore:&8Commands to manage other players.
    - type:PAPER
  RewardType: SHOP
  ForceInput: PLAYER
  ForceInputMessage: '&8Enter the name of a player you want to select.'
  Reward: PlayerCommandsSecret
  PriceType: NOTHING
  Message: ''
  ExtraPermission: ''
  InventoryLocation: 40
```

This approach ensures the `%input%` placeholder is properly set before loading `PlayerCommandsSecret`.

---
