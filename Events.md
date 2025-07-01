# 📣 Events – Hook into Genesis Behavior

Genesis provides several **custom Bukkit events** you can listen to for integrating your plugin with shop behavior.

These events fire at key moments like opening shops, selecting items, and completing purchases.

---

## 🧩 How to Listen to Genesis Events

Genesis events are standard Bukkit events. Just register a listener as you would for any other plugin:

```java
@EventHandler
public void onShopOpen(GenesisShopOpenEvent event) {
    Player player = event.getPlayer();
    player.sendMessage("You opened: " + event.getShop().getShopName());
}
```

Make sure to register your listener class in `onEnable()`:

```java
getServer().getPluginManager().registerEvents(new YourListenerClass(), this);
```

---

## 🗂️ Available Events

### 🏪 `GenesisShopOpenEvent`

Fired when a player opens a shop GUI.

```java
public class GenesisShopOpenEvent extends PlayerEvent {
    public Shop getShop();
    public boolean isCancelled();
    public void setCancelled(boolean);
}
```

Example:

```java
@EventHandler
public void onShopOpen(GenesisShopOpenEvent event) {
    if (!event.getPlayer().hasPermission("myplugin.shop.open")) {
        event.setCancelled(true);
    }
}
```

---

### 🛒 `GenesisItemSelectEvent`

Fired when a player clicks a shop item (before any conditions or costs are checked).

```java
public class GenesisItemSelectEvent extends PlayerEvent {
    public ShopItem getShopItem();
    public Shop getShop();
    public boolean isCancelled();
    public void setCancelled(boolean);
}
```

Use this to block interactions with specific items or apply custom behavior.

---

### ✅ `GenesisItemPurchaseEvent`

Fired **after** the item is successfully purchased (i.e., conditions met, prices paid, rewards given).

```java
public class GenesisItemPurchaseEvent extends PlayerEvent {
    public ShopItem getShopItem();
    public Shop getShop();
}
```

You can’t cancel this event — it has already happened — but you can use it for logging or triggering external logic (e.g., statistics, external database tracking).

---

## 🧠 Notes

- All events extend `PlayerEvent`, so `event.getPlayer()` is always available.
- Genesis does **not** currently fire an event for item hover or menu close.
- Custom RewardTypes and PriceTypes must implement their own logic; these events will not fire for internal shop mechanics like animated slots.

---

## 🔌 Advanced Use

Want to modify an item dynamically right before it's displayed?  
You can override or manipulate its `MenuItem` on `GenesisItemSelectEvent`:

```java
@EventHandler
public void onSelect(GenesisItemSelectEvent event) {
    ShopItem item = event.getShopItem();
    if (item.getShopItemName().equalsIgnoreCase("DailyReward")) {
        item.getMenuItemBuilder().setName("&eLimited Time!");
    }
}
```

---

## 📞 Need Custom Events?

If you want to request additional events (e.g. shop close, price evaluation), contact the plugin maintainer.

---

**Last updated:** June 2025
