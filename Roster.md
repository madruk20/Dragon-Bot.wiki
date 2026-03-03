# 👥 Roster Admin Menu

The Roster Menu is where you manage individual player records, character classes, and active statuses. Access this by typing `/config` and selecting the **Roster** tab.

---

> [!TIP]
> **Instant Lookup**
> You can skip the dropdown menu! When running `/config`, use the optional `character name` parameter to type a name directly. Dragon Bot will open the Roster Menu with that specific player already selected.

---

![Roster Menu](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/roster_menu_1.png)

---

### 🕹️ Navigation
The Roster Menu uses three specialized sets of buttons to help you cycle through large databases quickly. 

| Button Set | Emoji | Function |
| :--- | :--- | :--- |
| **List (Prev/Next)** | 📄 | Flips through **multiple pages** of the current list (e.g., Page 1 of 5). |
| **Class (Prev/Next)** | 🛡️ | Cycles through the different **Class Groupings** (e.g., jumping from Cleric to Warrior). |
| **Name (Prev/Next)** | 👤 | Cycles through the alphabetical list of **Individual Characters**. |

---

### 📋 Selection & Viewing Tools
* 🛡️ **Class Menu:** Dropdown to select a specific class for filtering or editing.
* 👥 **Character Menu:** Dropdown to select a specific player. Selecting a name opens their **[Status Sheet](https://github.com/madruk20/Dragon-Bot/wiki/DKP-Menu#-character-status-sheets)**.
* 👥 **All Characters:** Select this in the **Character Menu** to target the **entire roster** for mass actions.
* 📜 **Roster List:** Generates a list of all **Active** characters based on your **Class Menu** selection.
* 👻 **Inactive List:** Generates a list of every **Inactive** character based on your **Class Menu** selection.
* 📋 **View List:** Displays a list of all characters currently assigned to the selected class.

---

### ⚡ Character & Class Actions
* 👤 **Change Name:** Rename the currently selected character (Max 15 letters).
* 🔄 **Change Class:** Reassigns the selected character to the selected class.
* ✅ **Toggle Active:** Switch a character between **Active** (can bid/earn) and **Inactive**.
* 💎 **Toggle Dual:** Enable or disable the secondary **BOX** DKP pool for the character.
* ⚠️ **Delete Character:** Removes the selected character (or the **entire roster** if "All Characters" is selected).
* ✨ **Add Class:** Opens a window to create a new custom class and assign an archetype.
* 🗑️ **Delete Class:** Removes the selected class (Only if no characters are assigned to it).
* 🔙 **Admin Panel:** Returns you to the main `/config` settings hub.

---

### 🖥️ What's Displayed in the Roster Menu
* `Character`: Name of the character selected.
* `Class List Selected`: Name of the class selected.
* `Active Status`: Displays if character is `active` or `inactive`.
* `Dual DKP Status`: Displays if character has a secondary DKP pool enabled or disabled.

---

### 👤 Member Management
Use these options to keep your guild list up to date as members join, leave, or change names.

* **✏️ Change Character Name:** Select a member and click **Change Name**. 
    * *Note:* Names are limited to 15 characters and must be letters only.
    * *Identity Security:* To prevent confusion, the player's **real Discord name** is always displayed in parentheses next to their character name on the status sheet.
* **🛡️ Toggle Active Status:** Click **Toggle Active** to move a player in or out of the active raiding pool. 
    * *Important:* Inactive characters **cannot** bid on items or earn DKP from events.
* **📦 Toggle Box (Dual DKP):** Enables or disables the secondary DKP pool for alt/box characters.  This button is disabled if **Dual DKP** is **disabled** in the **[Settings Menu](https://github.com/madruk20/Dragon-Bot/wiki/Settings-Menu)**.
* **🗑️ Delete Character:** Removes a selected player from the database. 
* **👥 All Characters:** Selecting this from the **Character Menu** allows you to do certain actions to every character in the roster such as
toggling active status, toggle box status or delete the entire roster.

---

> [!CAUTION]
> **Wiping the Database**
> Selecting **"All Characters"** and clicking **Delete Character** will completely reset the entire game database.  Refer to the **[Backup Menu](https://github.com/madruk20/Dragon-Bot/wiki/Backup)** if you need to restore a deleted database.

---

### ⚔️ Class Configuration
Use these tools to define your roster class composition.

* **➕ Add Character Class:** Create a custom class (max 15 letters).
    * **Archetypes:** When creating a class, you can assign an **Archetype** to help categorize the role.

| Archetype | Description | Archetype | Description |
| :--- | :--- | :--- | :--- |
| **TNK** | Tank | **CST** | Caster |
| **HLR** | Healer | **SUP** | Support |
| **MLE** | Melee | **RNG** | Ranged |
* **❌ Delete Character Class:** Removes a class from the **Class Menu** list.
    * *Requirement:* You cannot delete a class if it is currently assigned to any player in the roster.  Dragon Bot keeps the **Warrior** class as a default class and cannot be deleted.
* **🔄 Change Character Class:** To reassign a player class, select their **Name**, select the new **Class**, and click **Change Class**.