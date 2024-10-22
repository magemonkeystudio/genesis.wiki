Every shopitem has a specific reward that players will get when they purchase it. There are many different kinds of reward types to choose from. Additionally more rewards can be added via [Addons](https://www.spigotmc.org/wiki/bossshoppro-addons/).  
  
Calculation support: Every numerical reward type supports simple calculations with raw numbers (excluding placeholders). Example:  
```yaml
RewardType: money
Reward: 120 * 64
```
## Items
Either one or a few items. Find out more about ItemData [here](https://www.spigotmc.org/wiki/bossshoppro-itemdata/).  
Example with one item:  
```yaml
    RewardType: item
    Reward:
    - - type:DIAMOND
      - amount:5
```
Example with multiple items:
```yaml
    RewardType: item
    Reward:
    - - type:WOOL
      - amount:10
      - durability:14
    - - type:WOOL
      - amount:10
      - durability:11
    - - type:WOOL
      - amount:10
      - durability:4
    - - type:WOOL
      - amount:10
      - durability:5
```
## Player Commands
One or multiple commands executed by the related player. As basically everywhere you can use different [placeholders](placeholders) here. The most common placeholder is **`%player%`** which will be replaced by the name of the affected player.  
Example with one command:   
```yaml
    RewardType: playercommand
    Reward:
    - warp spawn
```
Example with multiple commands:  
```yaml
    RewardType: playercommand
    Reward:
    - warp spawn
    - me has warped to the spawn
```
## Commands
One or multiple commands executed by the console. As basically everywhere you can use different [placeholders](placeholders) here. The most common placeholder is **`%player%`** which will be replaced by the name of the affected player.  
Example with one command:  
```yaml
    RewardType: command
    Reward:
    - say %player% just bought %itemname% for %price%
```
Example with multiple commands:  
```yaml
    RewardType: command
    Reward:
    - 'gamemode %player% 1'
    - 'tell %player% You are in creative mode now!'
```
## Op Commands
One or multiple commands executed by the player with op permissions. As basically everywhere you can use different [placeholders](https://www.spigotmc.org/wiki/bossshoppro-placeholders/) here. The most common placeholder is %player% which will be replaced by the name of the affected player.  
Example with one command:  
```yaml
    RewardType: opcommand
    Reward:
    - fly
```
Example with multiple commands:  
```yaml
    RewardType: opcommand
    Reward:
    - fly
    - give 4 64```