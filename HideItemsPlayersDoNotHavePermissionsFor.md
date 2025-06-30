# HideItemsPlayersDoNotHavePermissionsFor

This setting controls whether shop items requiring permissions are hidden from players who lack them.

```yaml
HideItemsPlayersDoNotHavePermissionsFor: false
```

### 🎛️ Behavior

- `true`: Items the player doesn't have permission for will be **hidden** from the menu.
- `false`: Items will still appear but can't be clicked or used.

### 🔧 Use case

Enable this to create upgrade paths, where one version of an item disappears when a permission is granted, and the next becomes visible — all in the same slot.
