# 🏪 Shops

This section contains example shop files included with Genesis. Use these examples to learn how to build different types of shops using various reward types, price types, and layouts.

Each shop has its own dedicated subpage for clarity.

---

## 📂 Example Shops
- [BungeeCordServers.yml](#bungeecordserversyml)
- [BuyShop.yml](#buyshopyml)
- [Commands.yml](#commandsyml)
- [GameShop.yml](#gameshopyml)
- [HugeShop.yml](#hugeshopyml)
- [LilyPadServers.yml](#lilypadserversyml)
- [Menu.yml](#menuyml)
- [PlayerCommands.yml](#playercommandsyml)
- [PointShop.yml](#pointshopyml)
- [Skulls.yml](#skullsyml)
- [WeekShop.yml](#weekshopyml)

---

### `BungeeCordServers.yml`

<details>
<summary>Show example</summary>

```yaml
shop:
  EarthGame:
    MenuItem:
      - type:BROWN_TERRACOTTA
      - amount:1
      - name:&aEarth Game
      - lore:&7Click to connect!
      - durability:3
    RewardType: BUNGEECORDSERVER
    Reward: earthgame
    PriceType: NOTHING
    ExtraPermission: ''
    InventoryLocation: 2

  Creative:
    MenuItem:
      - type:BLUE_TERRACOTTA
      - amount:1
      - name:&aCreative
      - lore:&7Click to connect!
    RewardType: BUNGEECORDSERVER
    Reward: creative
    PriceType: NOTHING
    ExtraPermission: ''
    InventoryLocation: 3

  HungerGames:
    MenuItem:
      - type:YELLOW_TERRACOTTA
      - amount:1
      - name:&aHunger Games
      - lore:&7Click to connect!
    RewardType: BUNGEECORDSERVER
    Reward: hungergames
    PriceType: NOTHING
    ExtraPermission: ''
    InventoryLocation: 4

  Survival:
    MenuItem:
      - type:BLACK_TERRACOTTA
      - amount:1
      - name:&aSurvival
      - lore:&7Click to connect!
    RewardType: BUNGEECORDSERVER
    Reward: survival
    PriceType: NOTHING
    ExtraPermission: ''
    InventoryLocation: 5

  PvP:
    MenuItem:
      - type:RED_TERRACOTTA
      - amount:1
      - name:&aPvP
      - lore:&7Click to connect!
    RewardType: BUNGEECORDSERVER
    Reward: pvp
    PriceType: NOTHING
    ExtraPermission: ''
    InventoryLocation: 6

  Factions:
    MenuItem:
      - type:PURPLE_TERRACOTTA
      - amount:1
      - name:&aFactions
      - lore:&7Click to connect!
    RewardType: BUNGEECORDSERVER
    Reward: factions
    PriceType: NOTHING
    ExtraPermission: ''
    InventoryLocation: 7

  ZombieV:
    MenuItem:
      - type:GREEN_TERRACOTTA
      - amount:1
      - name:&aZombieV &6&ONew!
      - lore:&7Click to connect!
    RewardType: BUNGEECORDSERVER
    Reward: zombiev
    PriceType: NOTHING
    ExtraPermission: ''
    InventoryLocation: 8
```

</details>

---

### `BuyShop.yml`

<details>
<summary>Show example</summary>

```yaml
ShopName: BuyShop
DisplayName: '&9&lBuyShop'
Command: buyshop
signs:
  text: '[BuyShop]'
  NeedPermissionToCreateSign: true
shop:
  Wool:
    MenuItem:
      - 'lore:&c10 Red, &110 Blue, &e10 Yellow and &a10 Green Wool #&cPrice: 400 Money'
      - name:&9Colored Wool
      - amount:40
      - type:YELLOW_WOOL
    RewardType: ITEM
    Reward:
      - - amount:10
        - type:RED_WOOL
      - - amount:10
        - type:BLUE_WOOL
      - - amount:10
        - type:YELLOW_WOOL
      - - amount:10
        - type:GREEN_WOOL
    PriceType: MONEY
    Price: 400.0
    Message: '&eYou bought colored Wool! Money left: &c%left%'
    ExtraPermission: ''
    InventoryLocation: 1
  Diamonds:
    MenuItem:
      - type:DIAMOND
      - amount:5
      - name:&95 Diamonds
      - 'lore1:&eClick &2left &eto buy &b%reward% &efor &c%price%&e.'
      - 'lore2:&eClick &2right &eto sell &c%price_right% &efor &b%reward_right%&e.'
    RewardType: ITEM
    Reward:
      - - type:DIAMOND
        - amount:5
    PriceType: MONEY
    Price: 5000
    Message: '&eYou bought %reward%! Money left: &c%left%'
    RewardType_right: MONEY
    Reward_right: 2500
    PriceType_right: ITEM
    Price_right:
      - - type:DIAMOND
        - amount:5
    Message_right: '&eYou just sold %price_right%!'
    ExtraPermission: ''
    InventoryLocation: 3
  ShadowArmor:
    MenuItem:
      - '%rewarditem_1%'
      - 'lore:&cPrice: 1500 Money'
    RewardType: ITEM
    Reward:
      - - type:LEATHER_CHESTPLATE
        - amount:1
        - name:&5ShadowArmor
        - color:110#10#140
        - enchantment:PROTECTION#10
    PriceType: MONEY
    Price: 1500
    Message: '&eYou bought 1 %itemname%! &eMoney left: &c%left%'
    ExtraPermission: ''
    InventoryLocation: 5
  Obsidian:
    MenuItem:
      - type:OBSIDIAN
      - amount:64
      - name:&964 Obsidian
      - 'lore:&cPrice: 10000 Money'
    RewardType: ITEM
    Reward:
      - - type:OBSIDIAN
        - amount:64
    PriceType: MONEY
    Price: 10000
    Message: '&eYou bought %reward%! Money left: &c%left%'
    ExtraPermission: ''
    InventoryLocation: 7
  GodApple:
    MenuItem:
      - '%rewarditem_1%'
      - name:&9%shopitemname%
      - 'lore:&cPrice: 10000 Money'
    RewardType: ITEM
    Reward:
      - - type:ENCHANTED_GOLDEN_APPLE
        - amount:1
    PriceType: MONEY
    Price: 10000
    Message: '&eYou bought 1 %itemname%! &eMoney left: &c%left%'
    ExtraPermission: ''
    InventoryLocation: 9
  EnchantUnbreaking:
    MenuItem:
      - type:ENCHANTED_BOOK
      - amount:1
      - name:&4[crown] &cEnchantment &4[crown]
      - 'lore1:&8Enchants the Item in your hand.'
      - 'lore2:&cPrice: 25 Exp Level'
      - 'lore4:&cOnly for VIPs!'
      - enchantment:UNBREAKING#3
    RewardType: ENCHANTMENT
    Reward: UNBREAKING#3
    PriceType: EXP
    Price: 25
    Message: '&eThe Enchantment Unbreaking III was added to your item!'
    ExtraPermission: Permission.Vip
    InventoryLocation: 19
  BossSword:
    MenuItem:
      - type:DIAMOND_SWORD
      - amount:1
      - name:&4[*] &c%shopitemname% &4[*]
      - 'lore:&cPrice: 2000 Points'
      - enchantment:SHARPNESS#5
      - enchantment:FIRE_ASPECT#2
    RewardType: ITEM
    Reward:
      - - type:DIAMOND_SWORD
        - amount:1
        - name:&cBossSword
        - lore:&8&o%player%'s Sword
        - enchantment:SHARPNESS#5
        - enchantment:FIRE_ASPECT#2
    PriceType: POINTS
    Price: 2000
    Message: '&eYou bought 1 %itemname%! Money left: &c%left%'
    ExtraPermission: ''
    InventoryLocation: 21
    Sound:
      Shopitem:
        Purchase: ENTITY_WITHER_DEATH:1:1.0
  Food:
    MenuItem:
      - '%rewarditem_1%'
      - lore:&cCosts %price%.#&8Food is shown when you are hungry only.
      - name:&2&lFood
    RewardType: ITEM
    Reward:
      - - amount:16
        - type:GRILLED_PORK
    PriceType: MONEY
    Price: 200.0
    Message: '&cYou just bought &2%reward% &cfor &2%price%.'
    ExtraPermission: ''
    InventoryLocation: 23
    Condition:
      - type:hunger
      - under:20
  Food_blockade:
    MenuItem:
      - name:&4&lNot available
      - type:BARRIER
    RewardType: NOTHING
    PriceType: NOTHING
    Message: '&cNot available!'
    ExtraPermission: ''
    InventoryLocation: 23
  Complex:
    MenuItem:
      - type:TORCH
      - amount:1
      - name:&9Torch
      - 'lore1:&cAn example that shows how complex shopitems can be.'
      - 'lore2:&eClick &2left &eto buy &b%reward% &efor &c%price%&e.'
      - 'lore3:&eClick &2right &eto sell &c%price_right% &efor &b%reward_right%&e.'
      - 'lore4:&eClick your &2mousewheel &eto sell &c%price_middle% &efor &b%reward_middle%&e.'
    RewardType: ITEM
    Reward:
      - - type:TORCH
        - amount:16
    PriceType: MONEY
    Price: 160
    Message: '&eYou bought %reward%! Money left: &c%left%'
    RewardType_right: MONEY
    Reward_right: 80
    PriceType_right: ITEM
    Price_right:
      - type:TORCH
      - amount:16
    Message_right: '&eYou just sold %price_right%!'
    RewardType_middle: MONEY
    Reward_middle: 5
    PriceType_middle: ITEMALL
    Price_middle:
      - - type:TORCH
    Message_middle: '&eYou just sold %price_middle%!'
    ExtraPermission: ''
    InventoryLocation: 25
  VeryComplex:
    MenuItem:
      - type:LOG
      - amount:1
      - name:&9Log
      - 'lore1:&cAn other example that shows how complex shopitems can be.'
      - 'lore2:&eClick &2left &eto buy &b%reward% &efor &c%price%&e.'
      - 'lore3:&eClick &2right &eto sell &c%price_right% &efor &b%reward_right%&e.'
      - 'lore4:&eClick &2shift left &eto buy &b%reward_shift_left% &efor &c%price_shift_left%&e.'
      - 'lore5:&eClick &2shift right &eto sell &c%price_shift_right% &efor &b%reward_shift_right%&e.'
    RewardType: ITEM
    Reward:
      - - type:LOG
        - amount:16
    PriceType: MONEY
    Price: 100
    Message: '&eYou bought %reward%! Money left: &c%left%'
    RewardType_right: MONEY
    Reward_right: 50
    PriceType_right: ITEM
    Price_right:
      - - type:LOG
        - amount:16
    Message_right: '&eYou just sold %price_right%!'
    RewardType_shift_left: ITEMALL
    Reward_shift_left:
      - type:LOG
      - amount:1
    PriceType_shift_left: MONEY
    Price_shift_left: 10
    Message_shift_left: '&eYou bought %reward_shift_left%! Money left: &c%left%'
    RewardType_shift_right: MONEY
    Reward_shift_right: 5
    PriceType_shift_right: ITEMALL
    Price_shift_right:
      - type:LOG
      - amount:1
    Message_shift_right: '&eYou just sold %price_shift_right%!'
    ExtraPermission: ''
    InventoryLocation: 27
  Back:
    MenuItem:
      - lore:&8Back to Menu
      - name:&cBack
      - amount:1
      - type:REDSTONE
    RewardType: SHOP
    Reward: menu
    PriceType: NOTHING
    Message: '&6Leaving the ItemShop...'
    ExtraPermission: ''
    InventoryLocation: 45
```

</details>

---

### `Commands.yml`

<details>
<summary>Show example</summary>

```yaml
ShopName: Commands
DisplayName: '&2&lCommands'
signs:
  text: '[Commands]'
  NeedPermissionToCreateSign: true
shop:
  warp_spawn:
    MenuItem:
      - name:&f&l&nWarp:&0 &2&lSpawn
      - amount:1
      - type:COMPASS
    RewardType: PLAYERCOMMAND
    Reward:
      - warp spawn
    PriceType: NOTHING
    Message: ''
    ExtraPermission: ''
    InventoryLocation: 1
  warp_pvp:
    MenuItem:
      - name:&f&l&nWarp:&0 &2&lPvP
      - amount:1
      - type:DIAMOND_SWORD
      - enchantment:SHARPNESS#5
      - itemflag:all
    RewardType: PLAYERCOMMAND
    Reward:
      - warp pvp
    PriceType: NOTHING
    Message: ''
    ExtraPermission: ''
    InventoryLocation: 2
  command_day:
    MenuItem:
      - lore:&cThis item is visible at night only.
      - name:&f&l&nCommand:&0 &2&lDay
      - amount:1
      - type:TORCH
    RewardType: COMMAND
    Reward:
      - time day %world%
    PriceType: NOTHING
    Message: '&8Set time to day.'
    ExtraPermission: ''
    InventoryLocation: 3
    Condition:
      - type:worldtime
      - between:11615:24000
  command_night:
    MenuItem:
      - lore:&cThis item is visible at day only.
      - name:&f&l&nCommand:&0 &2&lNight
      - amount:1
      - type:NETHERRACK
    RewardType: COMMAND
    Reward:
      - time night %world%
    PriceType: NOTHING
    Message: '&8Set time to night.'
    ExtraPermission: ''
    InventoryLocation: 3
    Condition:
      - type:worldtime
      - between:0:11615
  command_fly:
    MenuItem:
      - lore:&cThis example command is executed with op permissions.
      - name:&f&l&nCommand:&0 &2&lFly
      - amount:1
      - type:FEATHER
    RewardType: PLAYERCOMMANDOP
    Reward:
      - fly
    PriceType: NOTHING
    Message: ''
    ExtraPermission: ''
    InventoryLocation: 4
  command_feed:
    MenuItem:
      - 'lore:&cThis example command can not be executed in the "survival" world.'
      - name:&f&l&nCommand:&0 &2&lFeed
      - amount:1
      - type:GRILLED_PORK
    RewardType: PLAYERCOMMANDOP
    Reward:
      - feed %player%
    PriceType: NOTHING
    Message: '&6Enjoy your meal!'
    ExtraPermission: ''
    InventoryLocation: 5
    Condition:
      - type:world
      - dontmatch:survival
  command_feed_blocked:
    MenuItem:
      - 'lore:&cThis example command can not be executed in the "survival" world.'
      - name:&f&l&nCommand:&0 &2&lFeed
      - amount:1
      - type:PORK
    RewardType: NOTHING
    PriceType: NOTHING
    Message: '&cCan not be executed in the survival world.'
    ExtraPermission: ''
    InventoryLocation: 5
  Back:
    MenuItem:
      - type:REDSTONE
      - amount:1
      - name:&cBack
      - lore:&8Back to Menu
    RewardType: SHOP
    Reward: menu
    PriceType: NOTHING
    Message: '&6Leaving the ItemShop...'
    ExtraPermission: ''
    InventoryLocation: 27
```

</details>

---

### `GameShop.yml`

<details>
<summary>Show example</summary>

```yaml
ShopName: GameShop
DisplayName: '&2&lGameShop'
Command: gameshop
Sound:
  Shop:
    Open: ENTITY_WITHER_SPAWN:1:1
    ChangeShop: ENTITY_WITHER_SPAWN:1:1
signs:
  text: '[GameShop]'
  NeedPermissionToCreateSign: true
shop:
  sword_wood:
    MenuItem:
      - '%rewarditem_1%'
      - lore:&cCosts %price%.
    RewardType: ITEM
    Reward:
      - - type:WOOD_SWORD
        - amount:1
        - name:&1&lToy Sword
    PriceType: EXP
    Price: 4
    Message: '&2You have bought a new weapon for &c%price%&2.'
    ExtraPermission: ''
    InventoryLocation: 1
  sword_iron:
    MenuItem:
      - '%rewarditem_1%'
      - lore:&cCosts %price%.
    RewardType: ITEM
    Reward:
      - - type:IRON_SWORD
        - amount:1
        - name:&1&lTraditional Sword
    PriceType: EXP
    Price: 10
    Message: '&2You have bought a new weapon for &c%price%&2.'
    ExtraPermission: ''
    InventoryLocation: 2
  sword_stone_magic:
    MenuItem:
      - '%rewarditem_1%'
      - lore:&cCosts %price%.
    RewardType: ITEM
    Reward:
      - - enchantment:FIRE_ASPECT#5
        - enchantment:KNOCKBACK#4
        - type:STONE_SWORD
        - amount:1
        - name:&1&lAncient Sword
        - lore:&cCosts %price%.
    PriceType: EXP
    Price: 12
    Message: '&2You have bought a new weapon for &c%price%&2.'
    ExtraPermission: ''
    InventoryLocation: 3
  sword_iron_strong:
    MenuItem:
      - '%rewarditem_1%'
      - lore:&cCosts %price%.
    RewardType: ITEM
    Reward:
      - - type:IRON_SWORD
        - amount:1
        - name:&1&lTraditional Sword
    PriceType: EXP
    Price: 16
    Message: '&2You have bought a new weapon for &c%price%&2.'
    ExtraPermission: ''
    InventoryLocation: 4
  sword_diamond:
    MenuItem:
      - '%rewarditem_1%'
      - lore:&cCosts %price%.
    RewardType: ITEM
    Reward:
      - - enchantment:SHARPNESS#5
        - enchantment:FIRE_ASPECT#2
        - type:DIAMOND_SWORD
        - amount:1
        - name:&1&lNoble Sword
    PriceType: EXP
    Price: 24
    Message: '&2You have bought a new weapon for &c%price%&2.'
    ExtraPermission: ''
    InventoryLocation: 5
  weapon_cookie:
    MenuItem:
      - '%rewarditem_1%'
      - lore:&cCosts %price%.
    RewardType: ITEM
    Reward:
      - - enchantment:KNOCKBACK#10
        - enchantment:FIRE_ASPECT#10
        - type:COOKIE
        - amount:1
        - name:&4&lKiller Cookie &2&l[*]
    PriceType: EXP
    Price: 25
    Message: '&2You have bought a new weapon for &c%price%&2.'
    ExtraPermission: ''
    InventoryLocation: 6
  weapon_axe:
    MenuItem:
      - '%rewarditem_1%'
      - lore:&cCosts %price%.
    RewardType: ITEM
    Reward:
      - - enchantment:SHARPNESS#10
        - type:DIAMOND_AXE
        - amount:1
        - name:&4&lBerserk Axe
    PriceType: EXP
    Price: 30
    Message: '&2You have bought a new weapon for &c%price%&2.'
    ExtraPermission: Permission.VIP
    InventoryLocation: 7
  enchantment_SHARPNESS:
    MenuItem:
      - 'lore1:&6Enchant the sword in your hand.'
      - 'lore2:&cCosts 30 Exp levels.'
      - amount:1
      - type:ENCHANTED_BOOK
      - enchantment:SHARPNESS#4
    RewardType: enchantment
    Reward: SHARPNESS#4
    Message: '&2Successfully enchanted.'
    PriceType: EXP
    Price: 30
    InventoryLocation: 9
    Condition:
      - type:placeholdermatch
      - '%item_in_hand%:match:WOOD_SWORD,STONE_SWORD,IRON_SWORD,GOLD_SWORD,DIAMOND_SWORD'
  enchantment_SHARPNESS_blocked:
    MenuItem:
      - 'lore1:&6Enchant the sword in your hand.'
      - 'lore2:&cCosts 30 Exp levels.'
      - 'lore4:&cCan only be used when having a sword in your main hand.'
      - amount:1
      - type:ENCHANTED_BOOK
      - enchantment:SHARPNESS#4
    Message: '&cYou need to have a sword in your main hand.'
    RewardType: NOTHING
    PriceType: NOTHING
    InventoryLocation: 9
  bow_low:
    MenuItem:
      - '%rewarditem_1%'
      - lore:&cCosts %price%.
    RewardType: ITEM
    Reward:
      - - name:&2&lNoob Bow
        - amount:1
        - type:BOW
      - - amount:16
        - type:ARROW
    PriceType: EXP
    Price: 6
    Message: '&2You have bought a new weapon for &c%price%&2.'
    ExtraPermission: ''
    InventoryLocation: 10
  bow_medium:
    MenuItem:
      - '%rewarditem_1%'
      - lore:&cCosts %price%.
    RewardType: ITEM
    Reward:
      - - enchantment:POWER#2
        - enchantment:FLAME#1
        - type:BOW
        - amount:1
        - name:&2&lHunter Bow
      - - type:ARROW
        - amount:16
    PriceType: EXP
    Price: 10
    Message: '&2You have bought a new weapon for &c%price%&2.'
    ExtraPermission: ''
    InventoryLocation: 11
  bow_strong:
    MenuItem:
      - '%rewarditem_1%'
      - lore:&cCosts %price%.
    RewardType: ITEM
    Reward:
      - - enchantment:PUNCH#2
        - enchantment:POWER#4
        - type:BOW
        - amount:1
        - name:&2&lSoldier Bow
      - - type:ARROW
        - amount:16
    PriceType: EXP
    Price: 20
    Message: '&2You have bought a new weapon for &c%price%&2.'
    ExtraPermission: ''
    InventoryLocation: 12
  bow_infinity:
    MenuItem:
      - '%rewarditem_1%'
      - lore:&cCosts %price%.
    RewardType: ITEM
    Reward:
      - - name:&5&lInfinity Bow
        - amount:1
        - type:BOW
        - enchantment:INFINITY#1
        - enchantment:POWER#4
      - - amount:1
        - type:ARROW
    PriceType: EXP
    Price: 25
    Message: '&2You have bought a new weapon for &c%price%&2.'
    ExtraPermission: ''
    InventoryLocation: 13
  bow_ranger:
    MenuItem:
      - '%rewarditem_1%'
      - lore:&cCosts %price%.
    RewardType: ITEM
    Reward:
      - - name:&2&lRanger Bow
        - amount:1
        - type:BOW
        - enchantment:POWER#7
        - enchantment:PUNCH#10
      - - amount:16
        - type:ARROW
    PriceType: EXP
    Price: 30
    Message: '&2You have bought a new weapon for &c%price%&2.'
    ExtraPermission: ''
    InventoryLocation: 14
  potion_ninja:
    MenuItem:
      - '%rewarditem_1%'
      - lore:&cCosts %price%.
    RewardType: ITEM
    Reward:
      - - name:&5&lNinja Potion
        - amount:1
        - type:POTION
        - potioneffect:speed#2#120
        - potioneffect:jump#0#120
    PriceType: ITEM
    Price:
      - - amount:20
        - type:FEATHER
    Message: '&2You have bought a new potion for &c%price%&2.'
    ExtraPermission: ''
    InventoryLocation: 28
  potion_berserk:
    MenuItem:
      - '%rewarditem_1%'
      - lore:&cCosts %price%.
    RewardType: ITEM
    Reward:
      - - name:&5&lBerserk Potion
        - amount:1
        - type:POTION
        - potioneffect:increase_damage#2#120
        - potioneffect:confusion#1#120
    PriceType: ITEM
    Price:
      - - amount:1
        - type:GHAST_TEAR
      - - amount:1
        - type:IRON_SWORD
    Message: '&2You have bought a new potion for &c%price%&2.'
    ExtraPermission: ''
    InventoryLocation: 29
  potion_ghost:
    MenuItem:
      - '%rewarditem_1%'
      - lore:&cCosts 5 Player heads.
    RewardType: ITEM
    Reward:
      - - name:&5&lGhost Potion
        - amount:1
        - type:POTION
        - potioneffect:invisibility#2#120
        - potioneffect:night_vision#0#120
    PriceType: ITEM
    Price:
      - - amount:5
        - type:PLAYER_HEAD
    Message: '&2You have bought a new potion for &c5 Player heads&2.'
    ExtraPermission: ''
    InventoryLocation: 30
    Sound:
      Shopitem:
        Purchase: ENTITY_WITHER_DEATH:1:1.0
  potion_titan:
    MenuItem:
      - '%rewarditem_1%'
      - lore:&cCosts %price%.
    RewardType: ITEM
    Reward:
      - - name:&4&l[x] &5&lTitan Potion &4&l[x]
        - amount:1
        - type:POTION
        - potioneffect:regeneration#1#120
    PriceType: POINTS
    Price: 15
    Message: '&2You have bought a new potion for &c%price%&2.'
    ExtraPermission: ''
    InventoryLocation: 31
  potion_poison:
    MenuItem:
      - '%rewarditem_1%'
      - lore:&cCosts %price%.
      - lore:&7An example of a default vanilla potion.
    RewardType: ITEM
    Reward:
      - - amount:1
        - type:LINGERING_POTION
        - potion:POISON#false#true
    PriceType: POINTS
    Price: 10
    Message: '&2You have bought a new potion for &c%price%&2.'
    ExtraPermission: ''
    InventoryLocation: 32
  potion_weakness:
    MenuItem:
      - '%rewarditem_1%'
      - lore:&cCosts %price%.
      - lore:&7An example of a default vanilla potion.
    RewardType: ITEM
    Reward:
      - - amount:1
        - type:SPLASH_POTION
        - potion:WEAKNESS#true#false
    PriceType: POINTS
    Price: 6
    Message: '&2You have bought a new potion for &c%price%&2.'
    ExtraPermission: ''
    InventoryLocation: 33
  potion_luck:
    MenuItem:
      - '%rewarditem_1%'
      - lore:&cCosts %price%.
      - lore:&7An example of a default vanilla potion.
    RewardType: ITEM
    Reward:
      - - amount:1
        - type:POTION
        - potion:LUCK#false#false
    PriceType: POINTS
    Price: 5
    Message: '&2You have bought a new potion for &c%price%&2.'
    ExtraPermission: ''
    InventoryLocation: 34
  Back:
    MenuItem:
      - lore:&8Back to Menu
      - name:&cBack
      - amount:1
      - type:REDSTONE
    RewardType: SHOP
    Reward: menu
    PriceType: NOTHING
    Message: '&6Leaving the GameShop...'
    ExtraPermission: ''
    InventoryLocation: 36
```

</details>

---

### `HugeShop.yml`

<details>
<summary>Show example</summary>

```yaml
ShopName: HugeShop
DisplayName: '&l&nPages demonstration'
signs:
  text: '[hugeshop]'
  NeedPermissionToCreateSign: true
shop:
  book:
    MenuItem:
      - lore:&cThis example item costs %price%
      - amount:1
      - type:WRITTEN_BOOK
      - 'book:&lExample Book#&6Black_ixx'
    RewardType: ITEM
    Reward:
      - - type:WRITTEN_BOOK
        - amount:1
        - 'book:&lExample Book#&6Black_ixx'
        - bookpage:1#Hello World. This is some text at page 1.&0
        - bookpage:1#&0
        - bookpage:1#&0Color codes:&0
        - bookpage:1#&0&11 &22 &33 &44 &55 &66 &77 &88 &99 &00 &aa &bb &cc &dd &ee &ff&r &kk&r &ll&r &mm&r &nn&r &oo&r &rr&0
        - bookpage:1#&0
        - bookpage:1#&0
        - bookpage:1#&0
        - bookpage:1#&0
        - bookpage:1#&0
        - bookpage:1#&0
        - bookpage:1#&0
        - bookpage:1#&0End of page 1.
        - bookpage:2#&4&l&nRules&0
        - bookpage:2#&0- Do not &csteal&0
        - bookpage:2#&0- Do not &cspam&0
        - bookpage:2#&0- Do not &cgrief&0
        - bookpage:2#&0- Be friendly&0
        - bookpage:3#&l&nShop introduction&0
        - bookpage:3#&0
        - bookpage:3#&0Use '&1/shop&0' in order to open the server shop menu.
    PriceType: NOTHING
    Message: '&7You just got an example book for free!'
    ExtraPermission: ''
    InventoryLocation: 1
  stone2:
    MenuItem:
      - lore:&cThis example item costs %price%
      - name:&4&lExample Item 2
      - amount:1
      - type:COBBLESTONE
    RewardType: ITEM
    Reward:
      - - name:&8&l%player%'s stone
        - amount:1
        - type:COBBLESTONE
    PriceType: MONEY
    Price: 1000.0
    Message: '&7You just purchased an example item for %price%!'
    ExtraPermission: ''
    InventoryLocation: 46
  stone3:
    MenuItem:
      - lore:&cThis example item costs %price%
      - name:&4&lExample Item 3
      - amount:1
      - type:SANDSTONE
    RewardType: ITEM
    Reward:
      - - name:&8&l%player%'s stone
        - amount:1
        - type:SANDSTONE
    PriceType: MONEY
    Price: 1000.0
    Message: '&7You just purchased an example item for %price%!'
    ExtraPermission: ''
    InventoryLocation: 91
```

</details>

---

### `LilyPadServers.yml`

<details>
<summary>Show example</summary>

```yaml
ShopName: LilyPadServers
DisplayName: '&c&lLilyPadServers'
signs:
  text: '[LilyPadServers]'
  NeedPermissionToCreateSign: true
shop:
  EarthGame:
    MenuItem:
      - lore:&7Click to connect!
      - name:&aEarth Game
      - amount:1
      - type:BROWN_TERRACOTTA
    RewardType: PLAYERCOMMAND
    Reward:
      - server earthgame
    PriceType: NOTHING
    Message: ''
    ExtraPermission: ''
    InventoryLocation: 2
  Creative:
    MenuItem:
      - type:BLUE_TERRACOTTA
      - amount:1
      - name:&aCreative
      - lore:&7Click to connect!
    RewardType: PLAYERCOMMAND
    Reward: server creative
    PriceType: NOTHING
    ExtraPermission: ''
    InventoryLocation: 3
  HungerGames:
    MenuItem:
      - type:YELLOW_TERRACOTTA
      - amount:1
      - name:&aHunger Games
      - lore:&7Click to connect!
    RewardType: PLAYERCOMMAND
    Reward: server hungergames
    PriceType: NOTHING
    ExtraPermission: ''
    InventoryLocation: 4
  Survival:
    MenuItem:
      - type:BLACK_TERRACOTTA
      - amount:1
      - name:&aSurvival
      - lore:&7Click to connect!
    RewardType: PLAYERCOMMAND
    Reward: server survival
    PriceType: NOTHING
    ExtraPermission: ''
    InventoryLocation: 5
  PvP:
    MenuItem:
      - type:RED_TERRACOTTA
      - amount:1
      - name:&aPvP
      - lore:&7Click to connect!
    RewardType: PLAYERCOMMAND
    Reward: server pvp
    PriceType: NOTHING
    ExtraPermission: ''
    InventoryLocation: 6
  Factions:
    MenuItem:
      - type:PURPLE_TERRACOTTA
      - amount:1
      - name:&aFactions
      - lore:&7Click to connect!
    RewardType: PLAYERCOMMAND
    Reward: server factions
    PriceType: NOTHING
    ExtraPermission: ''
    InventoryLocation: 7
  ZombieV:
    MenuItem:
      - type:GREEN_TERRACOTTA
      - amount:1
      - name:&aZombieV &6&ONew!
      - lore:&7Click to connect!
    RewardType: PLAYERCOMMAND
    Reward: server zombiev
    PriceType: NOTHING
    ExtraPermission: ''
    InventoryLocation: 8
```

</details>

---

### `Menu.yml`

<details>
<summary>Show example</summary>

```yaml
ShopName: Menu
DisplayName: '&4&l&nBoss&1&l&nShop&0 &0&lMenu'
signs:
  text: '[Menu]'
  NeedPermissionToCreateSign: true
shop:
  glass1:
    MenuItem:
      - name:&2&l[radioactive]
      - amount:1
      - type:RED_STAINED_GLASS_PANE
    RewardType: NOTHING
    PriceType: NOTHING
    Message: ''
    ExtraPermission: ''
    InventoryLocation: 1
  glass2:
    MenuItem:
      - 'name: &2&l[radioactive]'
      - amount:1
      - type:BLUE_STAINED_GLASS_PANE
    RewardType: NOTHING
    PriceType: NOTHING
    Message: ''
    ExtraPermission: ''
    InventoryLocation: 2
  glass13:
    MenuItem:
      - name:&2&l[radioactive]
      - amount:1
      - type:BLUE_STAINED_GLASS_PANE
    RewardType: NOTHING
    PriceType: NOTHING
    Message: ''
    ExtraPermission: ''
    InventoryLocation: 4
  glass14:
    MenuItem:
      - name:&2&l[radioactive]
      - amount:1
      - type:BLUE_STAINED_GLASS_PANE
    RewardType: NOTHING
    PriceType: NOTHING
    Message: ''
    ExtraPermission: ''
    InventoryLocation: 5
  glass15:
    MenuItem:
      - name:&2&l[radioactive]
      - amount:1
      - type:BLUE_STAINED_GLASS_PANE
    RewardType: NOTHING
    PriceType: NOTHING
    Message: ''
    ExtraPermission: ''
    InventoryLocation: 6
  glass4:
    MenuItem:
      - name:&2&l[radioactive]
      - amount:1
      - type:BLUE_STAINED_GLASS_PANE
    RewardType: NOTHING
    PriceType: NOTHING
    Message: ''
    ExtraPermission: ''
    InventoryLocation: 8
  glass5:
    MenuItem:
      - name:&2&l[radioactive]
      - amount:1
      - type:RED_STAINED_GLASS_PANE
    RewardType: NOTHING
    PriceType: NOTHING
    Message: ''
    ExtraPermission: ''
    InventoryLocation: 9
  glass3:
    MenuItem:
      - name:&2&l[radioactive]
      - amount:1
      - type:BLUE_STAINED_GLASS_PANE
    RewardType: NOTHING
    PriceType: NOTHING
    Message: ''
    ExtraPermission: ''
    InventoryLocation: 10
  playerstats:
    MenuItem:
      - 'lore:&2Money: %balance%#&9Points: %balancepoints%'
      - name:&6[tools] &c&l%displayname% &6[tools]
      - amount:1
      - type:PLAYER_HEAD
      - playerhead:%name%
    RewardType: NOTHING
    PriceType: NOTHING
    Message: ''
    ExtraPermission: ''
    InventoryLocation: 14
  glass6:
    MenuItem:
      - name:&2&l[radioactive]
      - amount:1
      - type:BLUE_STAINED_GLASS_PANE
    RewardType: NOTHING
    PriceType: NOTHING
    Message: ''
    ExtraPermission: ''
    InventoryLocation: 18
  bungeecordserversmenu:
    MenuItem:
      - lore:&8Available Servers &7(Working with BungeeCord)
      - name:&c&lServers &6[x]
      - amount:1
      - type:COMPASS
    RewardType: SHOP
    Reward: BungeeCordServers
    PriceType: NOTHING
    Message: ''
    ExtraPermission: ''
    InventoryLocation: 22
  weekshopmenu:
    MenuItem:
      - lore:&7Get cheap offers every day of the week.
      - name:&e&l&nWeekShop
      - amount:1
      - type:APPLE
    RewardType: SHOP
    Reward: WeekShop
    PriceType: NOTHING
    Message: ''
    ExtraPermission: ''
    InventoryLocation: 23
  lilypadserversmenu:
    MenuItem:
      - lore:&8Available Servers &7(Working with LilyPad)
      - name:&c&lServers &6[x]
      - amount:1
      - type:WATER_LILY
    RewardType: SHOP
    Reward: lilypadservers
    PriceType: NOTHING
    Message: ''
    ExtraPermission: ''
    InventoryLocation: 24
  gameshopmenu:
    MenuItem:
      - lore:&8The true and only &4&lGameShop&8!
      - name:&4&l&nGameShop&0
      - amount:1
      - type:TNT
    RewardType: SHOP
    Reward: gameshop
    PriceType: NOTHING
    Message: ''
    ExtraPermission: ''
    InventoryLocation: 30
  commandsmenu:
    MenuItem:
      - lore:&8Here you can buy commands
      - name:&2&lCommands
      - amount:1
      - type:COMMAND
    RewardType: SHOP
    Reward: commands
    PriceType: NOTHING
    Message: ''
    ExtraPermission: ''
    InventoryLocation: 31
  buyshopmenu:
    MenuItem:
      - lore:&8Here you can buy Items
      - name:&9&lBuyShop &6[+]
      - amount:1
      - type:GLASS
    RewardType: SHOP
    Reward: buyshop
    PriceType: NOTHING
    Message: ''
    ExtraPermission: ''
    InventoryLocation: 32
  pointshopmenu:
    MenuItem:
      - 'lore1:&8Here you can buy Points'
      - 'lore3:&b&lYour Points: &r&9%balancepoints%'
      - 'lore4:&b&lYour Money: &r&9%balance%'
      - 'lore6:&cOnly for VIPs'
      - name:&6&lPointShop &a[v]
      - amount:1
      - type:DIAMOND
    RewardType: SHOP
    Reward: PointShop
    PriceType: NOTHING
    Message: ''
    ExtraPermission: Permission.Vip
    InventoryLocation: 33
  hugeshopmenu:
    MenuItem:
      - 'lore:'
      - name:&6&l&nPages demonstration
      - amount:1
      - type:CHEST
    RewardType: SHOP
    Reward: HugeShop
    PriceType: NOTHING
    Message: ''
    ExtraPermission: ''
    InventoryLocation: 34
  playercommandsmenu:
    MenuItem:
      - lore:&8Commands to manage other players.
      - name:&e&lPlayer Commands
      - type:paper
    ForceInput: PLAYER
    ForceInputMessage: '&8Enter the name of a player you want to select.'
    RewardType: SHOP
    Reward: playercommandssecret
    PriceType: NOTHING
    Message: ''
    ExtraPermission: ''
    InventoryLocation: 40
  skullsmenu:
    MenuItem:
      - lore:&8Here you can get Skulls
      - name:&e&lSkulls
      - type:PLAYER_HEAD
      - customskull:eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvYjFkZDRmZTRhNDI5YWJkNjY1ZGZkYjNlMjEzMjFkNmVmYTZhNmI1ZTdiOTU2ZGI5YzVkNTljOWVmYWIyNSJ9fX0=
    RewardType: SHOP
    Reward: skulls
    PriceType: NOTHING
    Message: ''
    ExtraPermission: ''
    InventoryLocation: 42
  glass7:
    MenuItem:
      - name:&2&l[radioactive]
      - amount:1
      - type:BLUE_STAINED_GLASS_PANE
    RewardType: NOTHING
    PriceType: NOTHING
    Message: ''
    ExtraPermission: ''
    InventoryLocation: 37
  glass12:
    MenuItem:
      - name:&2&l[radioactive]
      - amount:1
      - type:BLUE_STAINED_GLASS_PANE
    RewardType: NOTHING
    PriceType: NOTHING
    Message: ''
    ExtraPermission: ''
    InventoryLocation: 45
  glass8:
    MenuItem:
      - name:&2&l[radioactive]
      - amount:1
      - type:RED_STAINED_GLASS_PANE
    RewardType: NOTHING
    PriceType: NOTHING
    Message: ''
    ExtraPermission: ''
    InventoryLocation: 46
  glass9:
    MenuItem:
      - name:&2&l[radioactive]
      - amount:1
      - type:BLUE_STAINED_GLASS_PANE
    RewardType: NOTHING
    PriceType: NOTHING
    Message: ''
    ExtraPermission: ''
    InventoryLocation: 47
  glass16:
    MenuItem:
      - name:&2&l[radioactive]
      - amount:1
      - type:BLUE_STAINED_GLASS_PANE
    RewardType: NOTHING
    PriceType: NOTHING
    Message: ''
    ExtraPermission: ''
    InventoryLocation: 49
  glass17:
    MenuItem:
      - name:&2&l[radioactive]
      - amount:1
      - type:BLUE_STAINED_GLASS_PANE
    RewardType: NOTHING
    PriceType: NOTHING
    Message: ''
    ExtraPermission: ''
    InventoryLocation: 50
  glass18:
    MenuItem:
      - name:&2&l[radioactive]
      - amount:1
      - type:BLUE_STAINED_GLASS_PANE
    RewardType: NOTHING
    PriceType: NOTHING
    Message: ''
    ExtraPermission: ''
    InventoryLocation: 51
  glass10:
    MenuItem:
      - name:&2&l[radioactive]
      - amount:1
      - type:BLUE_STAINED_GLASS_PANE
    RewardType: NOTHING
    PriceType: NOTHING
    Message: ''
    ExtraPermission: ''
    InventoryLocation: 53
  glass11:
    MenuItem:
      - name:&2&l[radioactive]
      - amount:1
      - type:RED_STAINED_GLASS_PANE
    RewardType: NOTHING
    PriceType: NOTHING
    Message: ''
    ExtraPermission: ''
    InventoryLocation: 54
```

</details>

---

### `PlayerCommands.yml`

<details>
<summary>Show example</summary>

```yaml
#Note: In order for commands to work properly players need to open the shop via main menu where they are forced to select a target.
#Because of that simply do not give your players direct permissions to this shop.
ShopName: PlayerCommandsSecret
DisplayName: '&6&l%input% &0&lCommands'
shop:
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

</details>

---

### `PointShop.yml`

<details>
<summary>Show example</summary>

```yaml
ShopName: PointShop
DisplayName: '&1&lPointShop &a[v]'
signs:
  text: '[PointShop]'
  NeedPermissionToCreateSign: true
shop:
  100Points:
    MenuItem:
      - type:DIAMOND
      - amount:1
      - name:&6%reward%
      - 'lore:&cPrice: %price%'
    RewardType: POINTS
    Reward: 100
    PriceType: MONEY
    Price: 1000
    Message: '&eYou bought %reward%! Money left: &c%left%'
    ExtraPermission: ''
    InventoryLocation: 1
  500Points:
    MenuItem:
      - type:DIAMOND
      - amount:5
      - name:&6%reward%
      - 'lore:&cPrice: %price%'
    RewardType: POINTS
    Reward: 500
    PriceType: MONEY
    Price: 5000
    Message: '&eYou bought %reward%! Money left: &c%left%'
    ExtraPermission: ''
    InventoryLocation: 2
  1000Points:
    MenuItem:
      - type:DIAMOND
      - amount:10
      - name:&6%reward%
      - 'lore:&cPrice: %price%'
    RewardType: POINTS
    Reward: 1000
    PriceType: MONEY
    Price: 10000
    Message: '&eYou bought %reward%! Money left: &c%left%'
    ExtraPermission: ''
    InventoryLocation: 3
  500Money:
    MenuItem:
      - type:EMERALD
      - amount:5
      - name:&6%reward%
      - 'lore:&cPrice: %price%'
    RewardType: MONEY
    Reward: 500
    PriceType: POINTS
    Price: 100
    Message: '&eYou bought %reward%! Points left: &c%left%'
    ExtraPermission: ''
    InventoryLocation: 19
  1000Money:
    MenuItem:
      - type:EMERALD
      - amount:10
      - name:&6%reward%
      - 'lore:&cPrice: %price%'
    RewardType: MONEY
    Reward: 1000
    PriceType: POINTS
    Price: 200
    Message: '&eYou bought %reward%! Points left: &c%left%'
    ExtraPermission: ''
    InventoryLocation: 20
  5000Money:
    MenuItem:
      - type:EMERALD
      - amount:50
      - name:&6%reward%
      - 'lore:&cPrice: %price%'
    RewardType: MONEY
    Reward: 5000
    PriceType: POINTS
    Price: 1000
    Message: '&eYou bought %reward%! Points left: &c%left%'
    ExtraPermission: ''
    InventoryLocation: 21
  Back:
    MenuItem:
      - type:REDSTONE
      - amount:1
      - name:&cBack
      - lore:&8Back to Menu
    RewardType: SHOP
    Reward: menu
    PriceType: NOTHING
    Message: '&6Leaving the PointShop...'
    ExtraPermission: ''
    InventoryLocation: 27
```

</details>

---

### `Skulls.yml`

<details>
<summary>Show example</summary>

```yaml
ShopName: Skulls
DisplayName: '&e&lSkulls'
Command: skulls
signs:
  text: '[Skulls]'
  NeedPermissionToCreateSign: false
shop:
  skull_custom:
    MenuItem:
      - type:PLAYER_HEAD
      - name:&f&lCustom Skull Texture
      - customskull:eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvOWQ5Y2M1OGFkMjVhMWFiMTZkMzZiYjVkNmQ0OTNjOGY1ODk4YzJiZjMwMmI2NGUzMjU5MjFjNDFjMzU4NjcifX19
      - lore:&8Click to generate a custom skull
    RewardType: item
    Reward:
      - - type:PLAYER_HEAD
        - customskull:%input%
    PriceType: NOTHING
    Message: ''
    ExtraPermission: ''
    InventoryLocation: 1
    ForceInput: text
    ForceInputMessage: '&7Please enter the code of a custom skull texture. You can find texture codes here: &6https://minecraft-heads.com/custom/heads&8.\n&7Tip: The texture code usually starts with &6ey &7and can be found within the textboxes when you select a head.\n&7An example is shown here: &6https://i.gyazo.com/15f959cd994247a629720d9de052db78.png&7.\n&7You might need to re-click the custom skull button if you take to much time searching textures.'
  skull_hamburger:
    MenuItem:
      - '%rewarditem_1%'
      - lore:&8Click to get it
    RewardType: item
    Reward:
      - - type:PLAYER_HEAD
        - customskull:eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvYTZlZjFjMjVmNTE2ZjJlN2Q2Zjc2Njc0MjBlMzNhZGNmM2NkZjkzOGNiMzdmOWE0MWE4YjM1ODY5ZjU2OWIifX19
        - name:&f&lHamburger
    PriceType: NOTHING
    Message: ''
    ExtraPermission: ''
    InventoryLocation: 1
  skull_grass:
    MenuItem:
      - '%rewarditem_1%'
      - lore:&8Click to get it
    RewardType: item
    Reward:
      - - type:PLAYER_HEAD
        - customskull:eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvYzk1ZDM3OTkzZTU5NDA4MjY3ODQ3MmJmOWQ4NjgyMzQxM2MyNTBkNDMzMmEyYzdkOGM1MmRlNDk3NmIzNjIifX19
        - name:&f&lGrass
    PriceType: NOTHING
    Message: ''
    ExtraPermission: ''
    InventoryLocation: 2
  skull_stone:
    MenuItem:
      - '%rewarditem_1%'
      - lore:&8Click to get it
    RewardType: item
    Reward:
      - - type:PLAYER_HEAD
        - customskull:eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvZGMxNzU0ODUxZTM2N2U4YmViYTJhNmQ4ZjdjMmZlZGU4N2FlNzkzYWM1NDZiMGYyOTlkNjczMjE1YjI5MyJ9fX0=
        - name:&f&lStone
    PriceType: NOTHING
    Message: ''
    ExtraPermission: ''
    InventoryLocation: 3
  skull_chest:
    MenuItem:
      - '%rewarditem_1%'
      - lore:&8Click to get it
    RewardType: item
    Reward:
      - - type:PLAYER_HEAD
        - customskull:eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvZDVjNmRjMmJiZjUxYzM2Y2ZjNzcxNDU4NWE2YTU2ODNlZjJiMTRkNDdkOGZmNzE0NjU0YTg5M2Y1ZGE2MjIifX19
        - name:&f&lChest
    PriceType: NOTHING
    Message: ''
    ExtraPermission: ''
    InventoryLocation: 4
  skull_arrow_left:
    MenuItem:
      - '%rewarditem_1%'
      - lore:&8Click to get it
    RewardType: item
    Reward:
      - - type:PLAYER_HEAD
        - customskull:eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvNzM3NjQ4YWU3YTU2NGE1Mjg3NzkyYjA1ZmFjNzljNmI2YmQ0N2Y2MTZhNTU5Y2U4YjU0M2U2OTQ3MjM1YmNlIn19fQ==
        - name:&f&lArrow left
    PriceType: NOTHING
    Message: ''
    ExtraPermission: ''
    InventoryLocation: 5
  skull_arrow_right:
    MenuItem:
      - '%rewarditem_1%'
      - lore:&8Click to get it
    RewardType: item
    Reward:
      - - type:PLAYER_HEAD
        - customskull:eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvMWE0ZjY4YzhmYjI3OWU1MGFiNzg2ZjlmYTU0Yzg4Y2E0ZWNmZTFlYjVmZDVmMGMzOGM1NGM5YjFjNzIwM2Q3YSJ9fX0=
        - name:&f&lArrow right
    PriceType: NOTHING
    Message: ''
    ExtraPermission: ''
    InventoryLocation: 6
  skull_arrow_up:
    MenuItem:
      - '%rewarditem_1%'
      - lore:&8Click to get it
    RewardType: item
    Reward:
      - - type:PLAYER_HEAD
        - customskull:eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvNzNjZjE2NmE4MjZkODU1NDU0ZWQ0ZDRlYTVmZTMzZjNkZWVhYTQ0Y2NhYTk5YTM0OGQzOTY4NWJhNzFlMWE0ZiJ9fX0=
        - name:&f&lArrow up
    PriceType: NOTHING
    Message: ''
    ExtraPermission: ''
    InventoryLocation: 7
  skull_arrow_down:
    MenuItem:
      - '%rewarditem_1%'
      - lore:&8Click to get it
    RewardType: item
    Reward:
      - - type:PLAYER_HEAD
        - customskull:eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvMzhjYTc2MTVjYjgzN2Y2OTRlNDk2ZmY4YTk4NTNjZDdkYjVmZDg1NTI5ZGNhZDk4Yzc4YmEyNmMzZTRmNjg3In19fQ==
        - name:&f&lArrow down
    PriceType: NOTHING
    Message: ''
    ExtraPermission: ''
    InventoryLocation: 8
  skull_cactus:
    MenuItem:
      - '%rewarditem_1%'
      - lore:&8Click to get it
    RewardType: item
    Reward:
      - - type:PLAYER_HEAD
        - customskull:eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvMmY1ODViNDFjYTVhMWI0YWMyNmY1NTY3NjBlZDExMzA3Yzk0ZjhmOGExYWRlNjE1YmQxMmNlMDc0ZjQ3OTMifX19
        - name:&f&lCactus
    PriceType: NOTHING
    Message: ''
    ExtraPermission: ''
    InventoryLocation: 9
  skull_log_oak:
    MenuItem:
      - '%rewarditem_1%'
      - lore:&8Click to get it
    RewardType: item
    Reward:
      - - type:PLAYER_HEAD
        - customskull:eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvNTRhYWRhNGQ5ZmNlZGE5MDE4NjkxOGQ2Y2EzNWI5YTBlYWQ4ZTRiMTRjOWQ5NDI3MTU3ZWU5YjkzMzlkN2IxIn19fQ==
        - name:&f&lOak log
    PriceType: NOTHING
    Message: ''
    ExtraPermission: ''
    InventoryLocation: 10
  skull_log_spruce:
    MenuItem:
      - '%rewarditem_1%'
      - lore:&8Click to get it
    RewardType: item
    Reward:
      - - type:PLAYER_HEAD
        - customskull:eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvM2I4NDZjYTcxYmIzMzIxYzA5MDZiYjFiNTczYWFiYTIyNGE1MjhlYTgyNjM5MmRiM2I1N2YzNGQzMDcxZDMifX19
        - name:&f&lSpruce log
    PriceType: NOTHING
    Message: ''
    ExtraPermission: ''
    InventoryLocation: 11
  skull_log_birch:
    MenuItem:
      - '%rewarditem_1%'
      - lore:&8Click to get it
    RewardType: item
    Reward:
      - - type:PLAYER_HEAD
        - customskull:eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvYTk5MWYzYjczZWJiOWRlYzkxZWRkYzgzNjFjYTJmZWNmNTI4MGQyYzczM2VkYTllY2I2OTVmODNkMTU4MCJ9fX0=
        - name:&f&lBirch log
    PriceType: NOTHING
    Message: ''
    ExtraPermission: ''
    InventoryLocation: 12
  skull_log_jungle:
    MenuItem:
      - '%rewarditem_1%'
      - lore:&8Click to get it
    RewardType: item
    Reward:
      - - type:PLAYER_HEAD
        - customskull:eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvMjIzNWU5YjgzMmFlYjE4OGIzNTk1M2ZjMzhjMmM4ZjU1Y2U3YTQ0YTEyZGY4YmM5MzIxNzBmY2Q2NzU3YmYzIn19fQ==
        - name:&f&lJungle log
    PriceType: NOTHING
    Message: ''
    ExtraPermission: ''
    InventoryLocation: 13
  skull_lapis:
    MenuItem:
      - '%rewarditem_1%'
      - lore:&8Click to get it
    RewardType: item
    Reward:
      - - type:PLAYER_HEAD
        - customskull:eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvMjY1NGI2ZDk0OWE0NmQ4NmVjMDE1NDhjODkyYTU2OGI4Y2RhZDQ2NDZjYjJlMjk2ZDBkZDU4YWY3Nzk0NzEifX19
        - name:&f&lLapis ore
    PriceType: NOTHING
    Message: ''
    ExtraPermission: ''
    InventoryLocation: 14
  skull_diamond:
    MenuItem:
      - '%rewarditem_1%'
      - lore:&8Click to get it
    RewardType: item
    Reward:
      - - type:PLAYER_HEAD
        - customskull:eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvMTFlZDlhYmY1MWZlNGVhODRjZmNiMjcyOTdmMWJjNTRjZDM4MmVkZjg1ZTdiZDZlNzVlY2NhMmI4MDY2MTEifX19
        - name:&f&lDiamond ore
    PriceType: NOTHING
    Message: ''
    ExtraPermission: ''
    InventoryLocation: 15
  skull_eye:
    MenuItem:
      - '%rewarditem_1%'
      - lore:&8Click to get it
    RewardType: item
    Reward:
      - - type:PLAYER_HEAD
        - customskull:eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvMTdkYjE5MjNkMDNjNGVmNGU5ZjZlODcyYzVhNmFkMjU3OGIxYWZmMmIyODFmYmMzZmZhNzQ2NmM4MjVmYjkifX19
        - name:&f&lEye
    PriceType: NOTHING
    Message: ''
    ExtraPermission: ''
    InventoryLocation: 16
  skull_chicken:
    MenuItem:
      - '%rewarditem_1%'
      - lore:&8Click to get it
    RewardType: item
    Reward:
      - - type:PLAYER_HEAD
        - customskull:eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvNDViNGUyMjI5ZGU5NGMxNWRiZmNmMmJhZTQ5ZTgwZjBlNGQ2NTkxNGE0OWEzMTJjMDQxNzkyOWEyOWJiNyJ9fX0=
        - name:&f&lChicken
    PriceType: NOTHING
    Message: ''
    ExtraPermission: ''
    InventoryLocation: 17
  skull_bookcase:
    MenuItem:
      - '%rewarditem_1%'
      - lore:&8Click to get it
    RewardType: item
    Reward:
      - - type:PLAYER_HEAD
        - customskull:eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvN2Y2YmY5NThhYmQ3ODI5NWVlZDZmZmMyOTNiMWFhNTk1MjZlODBmNTQ5NzY4MjllYTA2ODMzN2MyZjVlOCJ9fX0=
        - name:&f&lBookcase
    PriceType: NOTHING
    Message: ''
    ExtraPermission: ''
    InventoryLocation: 18
  Back:
    MenuItem:
      - type:REDSTONE
      - amount:1
      - name:&cBack
      - lore:&8Back to Menu
    RewardType: SHOP
    Reward: menu
    PriceType: NOTHING
    Message: '&6Leaving the Skulls menu...'
    ExtraPermission: ''
    InventoryLocation: 27
```

</details>

---

### `WeekShop.yml`

<details>
<summary>Show example</summary>

```yaml
ShopName: WeekShop
DisplayName: '&1&lWeek Shop'
signs:
  text: '[WeekShop]'
  NeedPermissionToCreateSign: true
Command: weekshop
shop:
  Monday:
    MenuItem:
      - '%rewarditem_1%'
      - name:&6%shopitemname%
      - lore1:&6%shopitemname% &7is %material% day.
      - lore2:&7Click to purchase cheap %material%.
      - 'lore3:'
      - 'lore4: '
      - 'lore5:&cPrice: %price%.'
      - 'lore6:&2Receive: %reward%.'
    RewardType: ITEM
    Reward:
      - - type:COBBLESTONE
        - amount:64
    PriceType: MONEY
    Price: 800.0
    Message: '&7Purchased the &7%shopitemname% &7item.'
    ExtraPermission: ''
    InventoryLocation: 11
    Condition:
      - type:realweekday
      - equals:1
  Tuesday:
    MenuItem:
      - '%rewarditem_1%'
      - name:&6%shopitemname%
      - lore1:&6%shopitemname% &7is %material% day.
      - lore2:&7Click to purchase cheap %material%.
      - 'lore3:'
      - 'lore4: '
      - 'lore5:&cPrice: %price%.'
      - 'lore6:&2Receive: %reward%.'
    RewardType: ITEM
    Reward:
      - - type:LOG
        - amount:64
    PriceType: MONEY
    Price: 1100.0
    Message: '&7Purchased the &7%shopitemname% &7item.'
    ExtraPermission: ''
    InventoryLocation: 12
    Condition:
      - type:realweekday
      - equals:2
  Wednesday:
    MenuItem:
      - '%rewarditem_1%'
      - name:&6%shopitemname%
      - lore1:&6%shopitemname% &7is %material% day.
      - lore2:&7Click to purchase cheap %material%.
      - 'lore3:'
      - 'lore4: '
      - 'lore5:&cPrice: %price%.'
      - 'lore6:&2Receive: %reward%.'
    RewardType: ITEM
    Reward:
      - - type:IRON_INGOT
        - amount:16
    PriceType: MONEY
    Price: 1000.0
    Message: '&7Purchased the &7%shopitemname% &7item.'
    ExtraPermission: ''
    InventoryLocation: 13
    Condition:
      - type:realweekday
      - equals:3
  Thursday:
    MenuItem:
      - '%rewarditem_1%'
      - name:&6%shopitemname%
      - lore1:&6%shopitemname% &7is %material% day.
      - lore2:&7Click to purchase cheap %material%.
      - 'lore3:'
      - 'lore4: '
      - 'lore5:&cPrice: %price%.'
      - 'lore6:&2Receive: %reward%.'
    RewardType: ITEM
    Reward:
      - - type:GRILLED_PORK
        - amount:16
    PriceType: MONEY
    Price: 700.0
    Message: '&7Purchased the &7%shopitemname% &7item.'
    ExtraPermission: ''
    InventoryLocation: 14
    Condition:
      - type:realweekday
      - equals:4
  Friday:
    MenuItem:
      - '%rewarditem_1%'
      - name:&6%shopitemname%
      - lore1:&6%shopitemname% &7is %material% day.
      - lore2:&7Click to purchase cheap %material%.
      - 'lore3:'
      - 'lore4: '
      - 'lore5:&cPrice: %price%.'
      - 'lore6:&2Receive: %reward%.'
    RewardType: ITEM
    Reward:
      - - type:DIRT
        - amount:64
    PriceType: MONEY
    Price: 300.0
    Message: '&7Purchased the &7%shopitemname% &7item.'
    ExtraPermission: ''
    InventoryLocation: 15
    Condition:
      - type:realweekday
      - equals:5
  Saturday:
    MenuItem:
      - '%rewarditem_1%'
      - name:&6%shopitemname%
      - lore1:&6%shopitemname% &7is %material% day.
      - lore2:&7Click to purchase cheap %material%.
      - 'lore3:'
      - 'lore4: '
      - 'lore5:&cPrice: %price%.'
      - 'lore6:&2Receive: %reward%.'
    RewardType: ITEM
    Reward:
      - - type:REDSTONE
        - amount:64
    PriceType: MONEY
    Price: 1500.0
    Message: '&7Purchased the &7%shopitemname% &7item.'
    ExtraPermission: ''
    InventoryLocation: 16
    Condition:
      - type:realweekday
      - equals:6
  Sunday:
    MenuItem:
      - '%rewarditem_1%'
      - name:&6%shopitemname%
      - lore1:&6%shopitemname% &7is %material% day.
      - lore2:&7Click to purchase cheap %material%.
      - 'lore3:'
      - 'lore4: '
      - 'lore5:&cPrice: %price%.'
      - 'lore6:&2Receive: %reward%.'
    RewardType: ITEM
    Reward:
      - - type:OBSIDIAN
        - amount:8
    PriceType: MONEY
    Price: 2000.0
    Message: '&7Purchased the &7%shopitemname% &7item.'
    ExtraPermission: ''
    InventoryLocation: 17
    Condition:
      - type:realweekday
      - equals:7
  Monday_blocked:
    MenuItem:
      - name:&cNot available.
      - type:BLUE_STAINED_GLASS_PANE
    RewardType: NOTHING
    PriceType: NOTHING
    Message: ''
    ExtraPermission: ''
    InventoryLocation: 11
  Tuesday_blocked:
    MenuItem:
      - name:&cNot available.
      - type:GREEN_STAINED_GLASS_PANE
    RewardType: NOTHING
    PriceType: NOTHING
    Message: ''
    ExtraPermission: ''
    InventoryLocation: 12
  Wednesday_blocked:
    MenuItem:
      - name:&cNot available.
      - type:YELLOW_STAINED_GLASS_PANE
    RewardType: NOTHING
    PriceType: NOTHING
    Message: ''
    ExtraPermission: ''
    InventoryLocation: 13
  Thursday_blocked:
    MenuItem:
      - name:&cNot available.
      - type:RED_STAINED_GLASS_PANE
    RewardType: NOTHING
    PriceType: NOTHING
    Message: ''
    ExtraPermission: ''
    InventoryLocation: 14
  Friday_blocked:
    MenuItem:
      - name:&cNot available.
      - type:PURPLE_STAINED_GLASS_PANE
    RewardType: NOTHING
    PriceType: NOTHING
    Message: ''
    ExtraPermission: ''
    InventoryLocation: 15
  Saturday_blocked:
    MenuItem:
      - name:&cNot available.
      - type:GRAY_STAINED_GLASS_PANE
    RewardType: NOTHING
    PriceType: NOTHING
    Message: ''
    ExtraPermission: ''
    InventoryLocation: 16
  Sunday_blocked:
    MenuItem:
      - name:&cNot available.
      - type:CYAN_STAINED_GLASS_PANE
    RewardType: NOTHING
    PriceType: NOTHING
    Message: ''
    ExtraPermission: ''
    InventoryLocation: 17
  Moving_1:
    MenuItem:
      - name:&c[*]
      - type:BLUE_STAINED_GLASS_PANE
    RewardType: NOTHING
    PriceType: NOTHING
    Message: ''
    ExtraPermission: ''
    InventoryLocation: 1
    Condition:
      - type:realsecond
      - 'between:0-5#%45'
  Moving_2:
    MenuItem:
      - name:&c[*]
      - type:GREEN_STAINED_GLASS_PANE
    RewardType: NOTHING
    PriceType: NOTHING
    Message: ''
    ExtraPermission: ''
    InventoryLocation: 2
    Condition:
      - type:realsecond
      - 'between:6-10#%45'
  Moving_3:
    MenuItem:
      - name:&c[*]
      - type:YELLOW_STAINED_GLASS_PANE
    RewardType: NOTHING
    PriceType: NOTHING
    Message: ''
    ExtraPermission: ''
    InventoryLocation: 3
    Condition:
      - type:realsecond
      - 'between:11-15#%45'
  Moving_4:
    MenuItem:
      - name:&c[*]
      - type:RED_STAINED_GLASS_PANE
    RewardType: NOTHING
    PriceType: NOTHING
    Message: ''
    ExtraPermission: ''
    InventoryLocation: 4
    Condition:
      - type:realsecond
      - 'between:16-20#%45'
  Moving_5:
    MenuItem:
      - name:&c[*]
      - type:PURPLE_STAINED_GLASS_PANE
    RewardType: NOTHING
    PriceType: NOTHING
    Message: ''
    ExtraPermission: ''
    InventoryLocation: 5
    Condition:
      - type:realsecond
      - 'between:21-25#%45'
  Moving_6:
    MenuItem:
      - name:&c[*]
      - type:GRAY_STAINED_GLASS_PANE
    RewardType: NOTHING
    PriceType: NOTHING
    Message: ''
    ExtraPermission: ''
    InventoryLocation: 6
    Condition:
      - type:realsecond
      - 'between:26-30#%45'
  Moving_7:
    MenuItem:
      - name:&c[*]
      - type:CYAN_STAINED_GLASS_PANE
    RewardType: NOTHING
    PriceType: NOTHING
    Message: ''
    ExtraPermission: ''
    InventoryLocation: 7
    Condition:
      - type:realsecond
      - 'between:31-35#%45'
  Moving_8:
    MenuItem:
      - name:&c[*]
      - type:BLACK_STAINED_GLASS_PANE
    RewardType: NOTHING
    PriceType: NOTHING
    Message: ''
    ExtraPermission: ''
    InventoryLocation: 8
    Condition:
      - type:realsecond
      - 'between:36-40#%45'
  Moving_9:
    MenuItem:
      - name:&c[*]
      - type:BROWN_STAINED_GLASS_PANE
    RewardType: NOTHING
    PriceType: NOTHING
    Message: ''
    ExtraPermission: ''
    InventoryLocation: 9
    Condition:
      - type:realsecond
      - 'between:41-45#%45'
```

</details>

---