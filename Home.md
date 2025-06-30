# Genesis

**Genesis** is a powerful and flexible GUI and shop system plugin for Minecraft servers. It allows you to build completely custom inventory menus for shops, kits, warps, commands, and more — all through simple configuration files.

> Formerly known as **BossShopPro**, Genesis is maintained by MageMonkeyStudio and extends far beyond its predecessor with cleaner logic, better integrations, and full developer support.

---

## ✨ Features

- Fully customizable chest menus and shops
- Reward players with items, money, commands, permissions, and more
- Use multiple price types: money, points, items, exp, etc.
- Add conditions to show or hide buttons dynamically
- Full PlaceholderAPI support
- Built-in support for popular plugins (Vault, MythicMobs, ItemsAdder, etc.)
- Async-safe support for Folia
- Developer API for registering custom logic

---

## 📘 Wiki Structure

### 🔧 Setup
- [[Installation]] – How to install Genesis and its dependencies
- [[plugin.yml]] – Core plugin registration file
- [[Commands]] – All available `/genesis` and `/bossshop` commands
- [[Permissions]] – Permission nodes for accessing shops, features, and admin tools
- [[Placeholders]] – List of supported placeholders, including PlaceholderAPI and internal values

### ⚙️ Configuration (`config.yml`)
- [[Language]]
- [[ReloadAfterCreateShop]]
- [[EnableSigns]]
- [[MainShop]]
- [[HideItemsPlayersDoNotHavePermissionsFor]]
- [[CanPlayersSellItemsWithGreaterEnchants]]
- [[EnableTransactionLog]]
- [[SearchSubfoldersForShops]]
- [[AllowUnsafeEnchantments]]
- [[AllowSellingDamagedItems]]
- [[CheckStackSize]]
- [[InventoryFullDropItems]]
- [[ClickDelay]]
- [[ClickSpamKick]]
- [[MaxLineLength]]
- [[InputTimeout]]
- [[MoneyDisplay]]
- [[PointsDisplay]]
- [[NumberDisplay]]
- [[SellAllPlaceholderShowFinalReward]]
- [[ExpUseLevels]]
- [[AutoRefreshDelay]]
- [[ServerPinging]]
- [[BungeeCord]]
- [[MultiplierGroups]]
- [[PointsPlugin]]
- [[Sound]]

### 🗣️ Language & Display
- [[Language]] – Hub for all language files (`/lang/`)
- [[messages.yml]] – Customize plugin messages
- [[pagelayout.yml]] – Controls GUI layout, pagination, and shop size

### 🛍️ Shops
- [[Creating Shops]] – How to make shops and menus
- [[shops/Commands.yml]] – Example shop: warps and commands
- [[shops/PointShop.yml]] – Example shop: currency exchange
- [[shops/GameShop.yml]], [[shops/HugeShop.yml]], etc. – More examples
- [[shops/]] – Overview of the `/shops` folder and structure

### 💰 Logic System
- [[Reward Types]] – What players receive
- [[Price Types]] – What players must pay
- [[Conditions]] – Show/hide buttons based on logic
- [[ItemData]] – Modify items with custom tags, flags, and meta

### 🧩 Developer Info
- [[Genesis API]] – How to use the public API
- [[Events]] – Hook into Genesis behavior
- [[Addon Integration]] – How to build your own Genesis Addon

---

## 🧩 Genesis Addons & Supported Plugins

### 🔌 Genesis Addons

The following addons are developed specifically to extend Genesis:

> **Available Addons:**
> - *Coming soon...*

Genesis Addons are optional and not included in a default installation.

---

### 🤝 Supported Plugins

Genesis supports many popular Minecraft plugins out of the box:

- **Vault** – Economy system
- **PlayerPoints** – Points-based currency
- **TokenManager** – Tokens for price/reward
- **Jobs** – Jobs-based pricing
- **VotingPlugin** – Reward shops based on votes
- **Gringotts** – Item-based currency support
- **MythicMobs** – Reward integrations and placeholders
- **Kingdoms** – Custom condition support
- **ItemsAdder** – Display and item data integration
- **GadgetsMenu** – Cosmetic shop integration (via local JAR)
- **MagicCosmetics** – Cosmetic rewards
- **EpicSpawners**, **SilkSpawners** – Spawner item support
- **PlaceholderAPI** – Placeholder support in menus, rewards, prices, and conditions
- **BungeeCord** – Remote server switching or command execution
- **Folia** – Safe async support via Folia scheduler

See [[Installation]] for dependency details and setup.

---

## 📎 Links

- [Spigot Resource Page](https://www.spigotmc.org/resources/genesis-custom-gui-and-shop-creator-by-magemonkey-studio-formerly-bossshoppro.104824/)
- [GitHub Repository](https://github.com/magemonkeystudio/genesis)

---
