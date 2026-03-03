# 🛠️ Settings Admin Menu

The Settings Menu is the central hub for configuring how Dragon Bot operates. Access this menu by typing `/config` and selecting the **Settings** tab.

![Initial Setup](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/getting_started_2.png)

---

### 🗄️ System & Navigation
* **Quick Tabs:** Use the **Adjusts**, **Items**, **Events**, or **Roster** buttons to navigate to their admin panels.
* **Game/Auctioneer Menu:** Select a game database or item tooltip generator.
* **Time Zone Menu:** Select a time zone.
* **Enable/Disable DKP Buttons:** Enables or disables DKP features.
* **Check DKP Button:** Will check player DKP during auctions.
* **Dual DKP Button:** Activates a secondary DKP pool for every player in the roster.
* **Auction Options Button:** Displays a pop up window to configure auction bid restrictions and admin access.
* **Auction Type Button:** Toggles the Game/Auctioneer Menu.

---

### 🖥️ What's Displayed in the Settings Menu
* `Database`: Name of the current **LIVE** database.
* `DB Size`: Size of the current **LIVE** database.
* `Time Zone`: Time zone selected.
* `Auction Type`: Displays current auction rules (**SILENT** or **OPEN**).
* `Auctioneer`: Displays the current item tooltip generator.
* `Min Bid`: Displays minimum bid.
* `Max Bid`: Displays maximum bid.
* `Inc Bid`: Displays incremental bid.
* `Min Attendance`: Displays minimum attendance.
* `DKP Enabled`: Displays if DKP is ✅ **Enabled** or ❌ **Disabled**. 
* `Enforce DKP`: Displays if DKP checks are ✅ **Enabled** or ❌ **Disabled**.
* `Dual DKP`: Displays if secondary DKP pools are ✅ **Enabled** or ❌ **Disabled**.
* `Access`: Displays the role granted bot admin privileges. 

---

### 🌐 Global Setup
These settings define your environment and the core "mode" of the bot.

* **Select a Game:** Each game has its own independent database. 
    * *Note:* Data is **not** shared between games. If your game isn't listed, choose **Default**.
* **Select an Auctioneer:** Select the game item tooltips to be displayed during auctions. 
* **Select a Time Zone:** All auction and event timestamps will sync to this selection.
* **Enable/Disable DKP:** * **Enabled ✅:** The bot handles the full lifecycle (auctions ➡️ database entry ➡️ balance deduction).
    * **Disabled ❌:** The bot assumes you are only going to use it for auctions.

---

### ⚖️ Auction & Bidding Logic
Define how your loot council or bidding system functions.

* **Auction Type:** Toggle between **Silent** (Blind bidding; winner pays second highest bid + 1) or **Open** (Public bidding; winner pays top price).
* **Auctioneer Type/Game Type:** Toggle between the Game and Auctioneer menu drop down list.  By default this button is disabled if the current game selected has an auctioneer associated with it.
* **Enforce DKP Checks:** * When **ON**, the bot will block players from bidding more than they currently own.
    * When **OFF**, players can bid any amount regardless of their balance.
* **Dual DKP:** Enable this to create and track a secondary **BOX** point pool alongside the **MAIN** pool for all members.  Dragon Bot will deduct from this pool for **BOX** and **RESBOX** priority auction winners.  You can manually disable member **BOX** pools in the **[Roster Menu](https://github.com/madruk20/Dragon-Bot/wiki/Roster)**.

---

> [!CAUTION]
> Once **Dual DKP** is enabled, Dragon Bot will deduct **ANY** items labeled as **BOX** or **RESBOX** from the players secondary **BOX DKP** pool.  It is advised to decide whether you want a secondary pool **BEFORE** you start running events and auctions. 

---

### 📏 Auction Rules & Options
Click the **Auction Options** button to fine-tune your bidding restrictions and grant permissions.

| Option | Function |
| :--- | :--- |
| **Minimum Bid** | Sets the starting floor (e.g., items start at 3 DKP). |
| **Maximum Bid** | Sets a hard ceiling (e.g., no item can cost more than 25 DKP). |
| **Incremental Bid** | (Open Auctions Only) Players must outbid the lead by at least this much. |
| **Min. Attendance** | Blocks bidders who fall below your guild's attendance % requirement. |
| **Admin Role** | Paste a **Role ID** here to grant another role full access to the bot. |

---

### 💰 GDKP Mode
When **GDKP** is selected in the **Game Menu**, the bot shifts into "Gold DKP" mode:
* **Silent Auction Logic:** Unlike standard DKP, silent GDKP winners pay their **FULL** bid amount.
* **Pool Tracking:** Members can use `/pool` to see the total gold accumulated for the raid split.
* **Separate Database:** GDKP uses its own database for auctions and item tracking.  Refer to **[GDKP](https://github.com/madruk20/Dragon-Bot/wiki/GDKP)**
for more information.