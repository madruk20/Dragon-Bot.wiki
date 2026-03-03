# 👥 Roster Admin Menu

The Roster Menu is where you manage individual player records, character classes, and active statuses. Access this by typing `/config` and selecting the **Roster** tab.

---

> [!TIP]
> **Instant Lookup**
> You can skip the dropdown menu! When running `/config`, use the optional `character name` parameter to type a name directly. Dragon Bot will open the Roster Menu with that specific player already selected.

---

![Roster Menu](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/roster_menu_1.png)

---

### 📋 Navigation
* ⚙️ **View List**: With a class selected, click this button to view a list of characters with the class.
* **🔙 Admin Panel:** Click this to return to the main `/config` settings menu.
* 📄 **◀ List/List ▶:** Use these to flip through multiple pages of **Classes or Roster**.
* 🛡️ **◀ Class/Class ▶:** Use these to cycle through the list of **Classes**.
* 👤 **◀ Name/Name ▶:** Use these to cycle through the list of **Characters**.
* ⚔️ **Class Menu**: Drop down menu list of all character classes.
* 👥 **Character Menu**: Drop down menu list of all characters in the roster. Selecting a name will automatically display their **[Status Sheet](https://github.com/madruk20/Dragon-Bot/wiki/DKP-Menu#-character-status-sheets)**.
* **📜 Roster List:** Generates a list of all active characters sorted by name. Select from the **Class Menu**.
* **👻 Inactive List:** A list of every inactive character.  Select from the **Class Menu**. 
* **👥 All Characters:** Selects every character in the roster.  Select from the **Character Menu**.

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