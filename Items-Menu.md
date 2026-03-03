# 💰 Items Admin Menu

The Items Menu allows administrators to manually award loot, delete incorrect entries, and review a character's historical winnings. Access this menu via `/config` ➡️ **Items**.

---

> [!TIP]
> **Instant Lookup**
> When running `/config`, use the optional `character` parameter to type a name directly. The Items Menu will open with that specific player's loot history already loaded.

---

![Item Menu](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/item_1.png)

---

### 📋 Viewing & Navigation
* ⚖️ **Adjusts:** Select to navigate to the **[Adjustments Menu](https://github.com/madruk20/Dragon-Bot/wiki/Adjustments)**.
* 💰 **Items:** Select to navigate to the **[Items Menu](https://github.com/madruk20/Dragon-Bot/wiki/Items)**.
* 📝 **Events:** Select to navigate to the **[Events Menu](https://github.com/madruk20/Dragon-Bot/wiki/Events-Menu)**.
* 👥 **Roster:** Select to navigate to the **[Roster Menu](https://github.com/madruk20/Dragon-Bot/wiki/Roster)**.
* 🛠️ **Config:** Select to navigate to the **[Settings Menu](https://github.com/madruk20/Dragon-Bot/wiki/Settings-Menu)**.
* 📄 **◀ Item/Item ▶:** With a character selected, use these to flip through the list of **Items** won.
* 👤 **◀ Name/Name ▶:** Use these to cycle through the list of **Characters**.
* 💰 **Item Menu:** Drop down menu list of all character items.
* 👥 **Character Menu**: Drop down menu list of all characters in the roster. Selecting a name will automatically display their **[Status Sheet](https://github.com/madruk20/Dragon-Bot/wiki/DKP-Menu#-character-status-sheets)**.

---

### 🖥️ What's Displayed in the Items Menu
* `Character`: Name of the selected character.
* `Item`: Name of the item selected.
* `Date Filter`: Item filter applied to search results.
* `Item Type`: DKP pool item was deducted from.

---

### 📦 Managing Character Items
Select a character from the dropdown (or use the search parameter) to view their full history of won items. Use the **List Prev/Next** buttons to navigate through multiple pages.

* **➕ Adding an Item:** Click **Add Item** to manually award loot. 
    * **Fields:** Enter the Item Name, DKP Value, and Item Type.
    * **Item Types:** Leaving this blank defaults to **MAIN**. If you are using Dual DKP, type **BOX** to deduct from the character's secondary pool.
* **🗑️ Deleting an Item:** If an item was awarded in error, select it from the list and click **Delete Item**. 
    * *Note:* Deleting an item will automatically refund the DKP cost to the player's balance.

---

### 📅 Date Filters & Navigation
By default, Dragon Bot displays the most recent items. To look further back:

* **Change Date:** Click this button to filter by a specific timeframe.
    * **Reset:** Set the Month or Day to `0` to return to the default view.
    * **Search by Month:** Select a Month and Year to see all items won in that period.
    * **Search by Year:** Select only a Year to see all results from that entire year.