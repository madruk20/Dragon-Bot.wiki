# 📊 The DKP Menu

The `/dkp` command is the primary interface for players to view their standing, history, and the overall guild roster. It is a dynamic, multi-page menu that requires no external website.

---

> [!TIP]
> **Instant Lookup**
> You can skip the dropdown menu! When running `/dkp`, use the optional `character name` parameter to type a name directly. Dragon Bot will open the DKP Menu with that specific player already selected.

---

![Character Sheet](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/dkp_2.png)

---

### 👤 Character Status Sheets
By default, executing `/dkp` opens your own status sheet. You can also select any other member from the **Character Menu** to view their profile or type their name directly with the dkp command, e.g. `/dkp <character_name>`

**What’s inside the Status Sheet:**
* `Name`: Character Name (Real Discord Name)
* `Class`: Character Class
* `Current`: Total spendable **DKP** (Earned - Spent + Adjustments).
* `Earned`: Total **DKP** gained from event attendance.
* `Spent`: Total **DKP** used in auctions.
* `Adjustments`: Manual point changes (bonuses/penalties).
* `Attendance`: Rolling calculations for **30, 60, and 90-day** periods, plus lifetime stats.
* `History`: Quick view of the `Last Item` obtained and `Last Event` attended.
* `Metadata`: Join date, active status, and Dual-DKP (Box) settings.

---

### 📋 Navigating the Menus and Buttons
The **DKP Menu** uses a navigation menu system to help you sort through large rosters and long histories. Depending on what you are viewing, use the corresponding buttons:

* 📄 **◀ List/List ▶:** Use these to flip through multiple pages of **Items, Events, Classes, Items, Roster or Adjustments**.
* 🛡️ **◀ Class/Class ▶:** Use these to cycle through the list of **Classes**.
* 💰 **◀ Item/Item ▶:** Use these to cycle through the list of **Items**.
* 👤 **◀ Name/Name ▶:** Use these to cycle through the list of **Characters**.
* ⚙️ **Class List/Item List Button:** Use these to change the menu drop down list to **Class Menu** or **Item Menu**.
* 👥 **Character Menu**: Drop down menu list of all characters in the roster. Selecting a name will automatically display their **[Status Sheet](https://github.com/madruk20/Dragon-Bot/wiki/DKP-Menu#-character-status-sheets)**.
* 📦 **Item Menu**: Drop down menu list of all auctioned items.  Selecting an item will automatically display a list of all auction winners.
* ⚔️ **Class Menu**: Drop down menu list of all character classes. Selecting a class will automatically display all characters with the class.

---

> [!TIP]
> **Stuck on Page 1?**  If a navigation button is disabled (greyed out), it means there are no further pages or entries in that specific direction.

---

### 🖥️ What's Displayed in the DKP Menu
* `Character`: Name of the character selected.
* `Class/Item List`: Name of the currently selected class or item list.
* `Date Filter`: Date filter applied to search results.
* `Roster Filter`: Roster filter currently being applied to search results.

---

### 🌎 Global Records
These views provide "Master" data that isn't tied to a specific player:

* **📜 Master Events:** Displays the official raid record used for attendance calculations.  Select from the **Character Menu**.
* **📋 Roster List:** A master list of every character.  Select from the **Class Menu**.
* **👻 Inactive List:** A list of every inactive character.  Select from the **Class Menu**. 
* **💰 Item Pool:** Shows a global summary of every item won and the total DKP value circulated in the guild.  Select from the **Items Menu**.

---

### 📂 Historical Logs
Once a character is selected, use the buttons to dive into their specific history:

* **💎 Items:** A chronological list of all items won by the character and the price paid.
* **⚖️ Adjustments:** A log of manual **DKP** changes with reasons/notes.
* **📅 Events:** A record of all raid events the character attended.
* **❌ Missing Events:** Lists master events the player did *not* attend (useful for verifying attendance).
* **👤 Status:** Displays selected character **[Status Sheet](https://github.com/madruk20/Dragon-Bot/wiki/DKP-Menu#-character-status-sheets)**.

---

### 👤 The Character Menu - Selecting a Character
The **Character Menu** drop down list allows you to view every character in the roster:
* **Character List:** Selecting a character allows you to view stats such as **Events**, **Items**, and **Adjustments** for that character using the corresponding buttons.
* **Master Events:** Selecting **Master Events** allows you to view all recorded events.

![Character Sheet](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/dkp_5.png)

### ⚔️ The Class Menu - Roster & Filtering
The **Class Menu** drop down list allows you to view roster specific items: 

* **Roster List:** View the entire active roster in alphabetical order by default.
* **Inactive List:** View players who have been moved to the inactive roster.
* **Class Filtering:** View all members of a specific class (e.g., all Clerics).
* **Sorting & Filters:** Use the **Roster Filter** button to sort by:
    * `Top DKP` / `Top Attendance` / `Date Joined` / `Name`.

![Character Sheet](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/dkp_4.png)

### 💰 The Item Menu - Item Pool & Filtering
The **Item Menu** drop down list allows you to view items won and the total item pool:

* **Item Pool:** View the entire item list of won items and the total DKP pool.
* **Item Filtering:** Selecting an item from the menu drop down will display a list of auction winners.
* **Sorting & Filters:** Use the **Item Filter** button to sort by:
    * `Latest Won` / `Item Type` / `Alphabetical`.

![Character Sheet](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/dkp_3.png)

---

> [!TIP]
> **Deep History Search**
> Use the **Change Date** button to look back at specific months or years. 
> * Set Month/Day to `0` to reset to the current view.
> * Select just a **Year** to see the latest results for that entire year.

---