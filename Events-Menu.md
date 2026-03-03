# 📅 Events Admin Menu

The Events Menu is used to correct attendance mistakes, add missing raiders to past ticks, or remove events entirely. Access this panel via `/config` ➡️ **Events**.

---

> [!TIP]
> **Instant Lookup**
> Skip the scrolling! Use the optional `character` parameter when running `/config` to jump directly to a specific player's attendance record.

---

![Event Menu](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/event_menu_1.png)

---

### 📋 Viewing & Navigation
* ⚖️ **Adjusts:** Select to navigate to the **[Adjustments Menu](https://github.com/madruk20/Dragon-Bot/wiki/Adjustments)**.
* 💰 **Items:** Select to navigate to the **[Items Menu](https://github.com/madruk20/Dragon-Bot/wiki/Items)**.
* 📝 **Events:** Select to navigate to the **[Events Menu](https://github.com/madruk20/Dragon-Bot/wiki/Events-Menu)**.
* 👥 **Roster:** Select to navigate to the **[Roster Menu](https://github.com/madruk20/Dragon-Bot/wiki/Roster)**.
* 🛠️ **Config:** Select to navigate to the **[Settings Menu](https://github.com/madruk20/Dragon-Bot/wiki/Settings-Menu)**.
* ⚙️ **Event Type:** Toggle between **Events** and **Missing Events** menu lists.
* 📜 **◀ Event/Event ▶:** With a character selected, use these to flip through the list of **Events** or **Missing Events** attended.
* 👤 **◀ Name/Name ▶:** Use these to cycle through the list of **Characters**.
* 📄 **◀ List/List ▶:** Use these to flip through multiple pages of **Master Events**.
* ⚔️ **Attended/Missing Event Menu:** Drop down menu list of all character events/missing events.
* 👥 **Character Menu**: Drop down menu list of all characters in the roster. Selecting a name will automatically display their **[Status Sheet](https://github.com/madruk20/Dragon-Bot/wiki/DKP-Menu#-character-status-sheets)**.
* **📜 Master Events:** Displays the official raid record used for attendance calculations.  Select from the **Character Menu**.

---

### 🖥️ What's Displayed in the Events Menu
* `Character`: Name of the character selected.
* `Event`: Name of the selected event.
* `Date Filter`: Date filter applied to search results.
* `Event Type`: Displays if event is an **Attended Event** or a **Missing Event**.

---

### 👤 Individual Attendance (Character Events)
By default, this menu shows **Attended Events**. Select a character from the **Character Menu** to view their history, organized by the latest date.

* **🗑️ Removing an Event:**
> 1. Select a character from the menu.
> 2. Select the specific event from the list.
> 3. Click **Delete Event** to remove credit.

* **➕ Adding a Missing Event:** 
> 1. Click the **Event Type** button to switch to **Missing Events**.
> 2. Select the event from the updated list.
> 3. Click the **Add Event** button to award credit.

---

> [!NOTE]
> You can also add an event to a character by **Event ID**.  Use the `/add event <event_id>` command in a voice channel to add
the event to every character in the channel.

---

### 🌍 Master Event Records
To manage the guild-wide raid history, select **Master Events** from the Character dropdown list.

* **🛡️ Deleting a Master Record:** Selecting an event here and clicking **Delete Event** will remove that record for **EVERYONE** in the guild. 
* **⚠️ Automatic Cleanup:** When a Master Event is deleted, Dragon Bot automatically wipes all associated individual character credits and recalculates attendance percentages.
* **Creation Rule:** New Master Events can only be created using the `/event` command; they cannot be manually "inserted" from this menu.
* **Master Event Selection:** Selecting a master event displays a list of all characters associated with the event.  You can scroll through the list using the **◀ List/List ▶** buttons.

---

### 🗓️ Date Filtering
Use the **Change Date** button to audit older raid cycles:

* **Reset:** Set Month/Day to `0` to return to the default (current) view.
* **Monthly Audit:** Select Month + Year to see every raid tick from that specific month.
* **Yearly Audit:** Select only a Year to see the latest results from that entire year.