## 🧩 Genesis Addons & Supported Plugins

Genesis supports two kinds of integrations: **custom Genesis Addons** and **support for external plugins**.

### 🔌 Genesis Addons

Genesis Addons are standalone plugins developed to extend Genesis with new functionality. These addons register custom:

- `RewardType`s – e.g. give custom tokens, run advanced effects
- `PriceType`s – e.g. consume special resources or plugin-specific currencies
- `ConditionType`s – e.g. check factions, territories, cooldowns
- `ItemDataPart`s – e.g. for rendering or parsing unique item data

Addons are registered at runtime and can hook into Genesis using the provided public API. See [[Addon Integration]] for how to create your own addon.

> Example Addons:
> - `Genesis-Divinity` – Adds support for Divinity skills, item data, and socket-based logic.
> - `Genesis-Codex` – Adds support for unlocking entries from shops or menus.

---

### 🤝 Supported Plugins

Genesis has out-of-the-box support for many common plugins:

- **Vault** – Money economy
- **PlayerPoints** – Points-based currency
- **TokenManager** – Token integration
- **Jobs** – Job-based pricing/rewards
- **VotingPlugin** – Voting shop integration
- **Gringotts** – Item-based currency
- **MythicMobs** – Rewarding mobs and handling placeholders
- **Kingdoms** – Kingdom-based condition checks
- **ItemsAdder** – Custom item format support
- **GadgetsMenu** – Cosmetics menu hooks (via local JAR)
- **MagicCosmetics**
- **EpicSpawners**, **SilkSpawners** – Mob spawner features
- **PlaceholderAPI** – Dynamic placeholders in conditions and item data
- **BungeeCord** – Remote commands and cross-server shops
- **Folia** – Safe multi-threading via Folia scheduler support

See the [[Installation]] page for required dependencies and optional integration steps.

---
