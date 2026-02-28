# 📊 The DKP Menu

The `/dkp` command is the primary interface for players to view their standing, history, and the overall guild roster. It is a dynamic, multi-page menu that requires no external website.

---

### 👤 Character Status Sheets
By default, executing `/dkp` opens your own status sheet. You can also select any other member from the **Character Menu** to view their profile.

**What’s inside the Status Sheet:**
* **DKP Overview:**
    * `Current`: Total spendable **DKP** (Earned - Spent + Adjustments).
    * `Earned`: Total **DKP** gained from event attendance.
    * `Spent`: Total **DKP** used in auctions.
    * `Adjustments`: Manual point changes (bonuses/penalties).
* **Attendance:** Rolling calculations for **30, 60, and 90-day** periods, plus lifetime stats.
* **History:** Quick view of the `Last Item` obtained and `Last Event` attended.
* **Metadata:** Join date, active status, and Dual-DKP (Box) settings.

![Character Sheet](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/dkp_2.png)

---

### 📂 Historical Logs
Once a character is selected, use the buttons to dive into their specific history. Use the ⬅️ **Previous** and **Next** ➡️ buttons to navigate through multiple pages.

* **💎 Items:** A chronological list of all items won by the character and the price paid.
* **⚖️ Adjustments:** A log of manual **DKP** changes with reasons/notes.
* **📅 Events:** A record of all raid events the character attended.
* **❌ Missing Events:** Lists master events the player did *not* attend (useful for verifying attendance).

---

### 📋 Roster & Filtering
The **Class List** and **Roster List** options allow you to view the guild at scale. 

* **Class Filtering:** View all members of a specific class (e.g., all Clerics).
* **Inactive List:** View players who have been moved to the inactive roster.
* **Sorting & Filters:** Use the **Roster Filter** button to sort by:
    * `Top DKP` / `Top Attendance` / `Date Joined` / `Name`.

> [!TIP]
> **Deep History Search**
> Use the **Change Date** button to look back at specific months or years. 
> * Set Month/Day to `0` to reset to the current view.
> * Select just a **Year** to see the latest results for that entire year.

---

### 🌎 Global Records
These views provide "Master" data that isn't tied to a specific player:

* **📜 Master Events:** Displays the official raid record used for attendance calculations.
* **📦 Item List:** A master list of every item in the database. 
    * *Tip:* Select an item to see all characters who have won it.
* **💰 Item Pool:** Shows a global summary of every item won and the total DKP value circulated in the guild.

![Global Records](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/dkp_10.png)