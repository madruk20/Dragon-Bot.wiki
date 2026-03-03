# 💾 Database Backups & Recovery

Dragon Bot includes a backup system to safeguard DKP data. Access the backup menu by typing `/backup`.

---

> [!IMPORTANT]
> **Database Scope**
> Backups are specific to your **currently selected game** in the Settings Menu. Dragon Bot does **not** perform backups for GDKP databases or empty rosters.

---

![Backup Menu](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/backup_1.png)

---

### 📋 Navigating the Backup Menu
The backup system uses a simple menu to select backups to copy or restore.
* 📜 **Backup Menu:** Lists the currently saved backups.
* 📍 **Restore Point Buttons:** Use this with a backup selected to save the backup to that slot.
* 🔄 **Restore Button**: Restores the currently selected database to be the new **LIVE** database.
* 💾 **Copy Button:** Use this to create a downloadable backup of your current **LIVE** database.

---

### 🖥️ What's Displayed in the Backup Menu
* `Database`: Game type of the current database.
* `Time Zone`: Current time zone the bot is synced to.
* `DB Size`: Total size of database in megabytes.
* `Selected Restore Point`: Currently selected database from the drop down menu list.

---

### 🛡️ Tiers of Data Protection

Dragon Bot manages backups in the **Backup Menu** drop down menu list in the following order:

1. **🟢 LIVE Database:** The current active database.
2. **♻️ The Undo Restore Point (1 Slot):** Every time you restore an old backup, Dragon Bot saves your *current* state first. If the restoration was a mistake, you can immediately jump back.
3. **📍 Manual Restore Points (3 Slots):** Labeled **MANUAL SAVE POINT 1-3**, these allow you to manually save a database backup. 
4. **💾 Automatic Snapshots (20 Slots):** The bot automatically saves your database every **12 hours**. It maintains the 20 most recent copies (covering ~10 days). Once the 20th slot is filled, the oldest snapshot is overwritten.

---

### 🛠️ How to Manage Backups

#### **Creating a Manual Save Point**
1. Ensure your desired game is selected in `/config`.
2. Execute `/backup` and click one of the three 📍 **Restore Point** buttons (1, 2, or 3).
3. *Note:* If a save already exists in that slot, it will be overwritten by the new data.

#### **Restoring a Previous State**
1. Select a backup from the **Dropdown Menu**.
2. Confirm the restoration.
3. Dragon Bot will move your current 🟢 **LIVE** database to the ♻️ **Undo Restore Point** slot (top of the list) and replace it with the selected backup.

#### **Downloading your Database**
You can generate a physical copy of your 🟢 **LIVE** database to keep on your own PC.
* **Format:** Clicking the **Copy** button generates a file for you to save.
* **Limit:** Discord limits uploads to **10 MB** (non-Nitro). If your database exceeds this size, the bot cannot upload the file.