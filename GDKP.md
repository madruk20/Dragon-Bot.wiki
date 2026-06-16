# 🪙 GDKP Mode

GDKP (Gold DKP) allows guilds and pugs to run auctions using in-game currency rather than accumulated points. In this mode, Dragon Bot tracks the "Gold Pool" for the final raid split.

---

### ⚙️ 1. GDKP Setup
To transition the bot into GDKP mode, navigate to `/config` ➡️ **Settings**:

1. **Select Game:** Choose **GDKP** from the `Select a Game` dropdown.
2. **Choose Auctioneer:** Click the **Auctioneer Type** button and select the game (e.g., *EverQuest* or *WoW*) from the `Select an Auctioneer` list. This ensures item tooltips show the correct stats for your run.
3. **Timezone:** Ensure your timezone is set correctly for the event log.

---

### ⚔️ 2. Starting the Run
Before the first boss drops loot, you must populate the temporary GDKP roster:

* **Command:** `/recruit`
* **Requirement:** All participants must be in the **same Voice Channel** as the Admin. 
* **Effect:** This adds all present members to the GDKP database, making them eligible to bid.  You can add more players as they come in using the `/recruit` command at any time.  Dragon Bot will only add players that are not already in the roster.

---

### 💰 3. Bidding & The Gold Pool
GDKP auctions function similarly to standard DKP, with a few critical logic changes:

* **Full-Price Silent Auctions:** Unlike standard DKP (which uses 2nd-price logic), GDKP silent auctions charge the winner their **FULL** bid amount.
* **No Balance Checks:** The bot will **not** check a player's DKP balance, as it assumes bidding is done with in-game currency.
* **The Pool Command:** At any time, Admins or Members can type `/pool` to view the total accumulated gold and a list of all items won.

---

> [!TIP]
> **Alternative Pool View**
> You can also view the total pool via the `/dkp` menu:
> Click **Item List** ➡️ Select **Item Pool** from the dropdown.

---

### 🔧 4. Corrections & Manual Edits
If a mistake is made (wrong winner, incorrect bid amount):
* Use `/config` to access the **Items** or **Adjusts** sub-menus.
* You can manually delete an item or adjust a "bid" amount to fix the final pool total.

---

### 🧹 5. Resetting for the Next Run
Because GDKP is usually session-based, you must clear the database before your next raid.

1. Go to `/config` ➡️ **Roster**.
2. Select **All Characters** from the `Select a Character` dropdown.
3. Click the **Delete Character** button.

---

> [!CAUTION]
> **Verify Your Database!**
> Ensure you have the **GDKP Database** selected in the Settings Menu before clicking Delete. You do not want to accidentally wipe your main Guild DKP roster!  If you make a mistake, you can restore your guild database using the Backup Menu.

---