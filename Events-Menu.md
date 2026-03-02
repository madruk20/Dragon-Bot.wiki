# 📅 Events Admin Menu

The Events Menu is used to correct attendance mistakes, add missing raiders to past ticks, or remove events entirely. Access this panel via `/config` ➡️ **Events**.

> [!TIP]
> **Instant Lookup**
> Skip the scrolling! Use the optional `character` parameter when running `/config` to jump directly to a specific player's attendance record.

---

### 👤 Individual Attendance (Character Events)
By default, this menu shows **Attended Events**. Select a character to view their history, organized by the latest date.

* **🗑️ Removing an Event:** If a player was given credit by mistake, select the event and click **Delete Event**.
* **➕ Adding a Missing Event:** 1. Click the **Events Toggle** button to switch the mode to **Missing Events**.
    2. The list will now show events that the player *did not* attend.
    3. Select the desired event and click **Add Event** to award them credit.

![Attendance Management](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/event_menu_3.png)

---

### 🌍 Master Event Records
To manage the guild-wide raid history, select **Master Events** from the Character dropdown list.

* **🛡️ Deleting a Master Record:** Selecting an event here and clicking **Delete Event** will remove that record for **EVERYONE** in the guild. 
* **⚠️ Automatic Cleanup:** When a Master Event is deleted, Dragon Bot automatically wipes all associated individual character credits and recalculates attendance percentages.
* **Creation Rule:** New Master Events can only be created using the `/event` command; they cannot be manually "inserted" from this menu.

---

### 🗓️ Date Filtering
Use the **Change Date** button to audit older raid cycles:

* **Reset:** Set Month/Day to `0` to return to the default (current) view.
* **Monthly Audit:** Select Month + Year to see every raid tick from that specific month.
* **Yearly Audit:** Select only a Year to see the latest results from that entire year.

---

### 🔄 Admin Navigation
Quickly jump to other management panels using the tabs at the bottom:
* **Adjusts** — Manual DKP bonuses/penalties.
* **Items** — Loot history and manual awards.
* **Roster** — Character and class management.
* **Config** — Main bot settings.

---

### 🔗 Quick Navigation
[🏠 Wiki Home](https://github.com/madruk20/Dragon-Bot/wiki/Home) | [📅 Event Command](https://github.com/madruk20/Dragon-Bot/wiki/Events) | [⚙️ Settings Menu](https://github.com/madruk20/Dragon-Bot/wiki/Settings-Menu)