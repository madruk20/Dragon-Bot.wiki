# 🛠️ Settings Menu

The Settings Menu is the central hub for configuring how Dragon Bot operates. Access this menu by typing `/config` and selecting the **Settings** tab.

![Initial Setup](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/getting_started_2.png)

---

### 🌐 Global Setup
These settings define your environment and the core "mode" of the bot.

* **Select a Game:** Each game has its own independent database. 
    * *Note:* Data is **not** shared between games. If your game isn't listed, choose **Default**.
* **Select a Time Zone:** All auction and event timestamps will sync to this selection.
* **Enable/Disable DKP:** * **Enabled ✅:** The bot handles the full lifecycle (auctions ➡️ database entry ➡️ balance deduction).
    * **Disabled ❌:** The bot acts as an auction timer only.
* **Admin Role:** By default, only the **Server Owner** can run admin commands. Paste a **Role ID** here to grant another role full access to the bot.

---

### ⚖️ Auction & Bidding Logic
Define how your loot council or bidding system functions.

* **Auction Type:** Toggle between **Silent** (Blind bidding; winner pays second highest bid + 1) or **Open** (Public bidding; winner pays top price).
* **Auctioneer Type:** Manually change which game database the bot uses for item tooltips.
* **Enforce DKP Checks:** * When **ON**, the bot will block players from bidding more than they currently own.
    * When **OFF**, players can bid any amount regardless of their balance.
* **Dual DKP:** Enable this to create and track a secondary **BOX** point pool alongside the **MAIN** pool for all members.  Dragon Bot will deduct from this pool for **BOX** and **RESBOX** priority auction winners.  You can manually disable member **BOX** pools in the **[Roster Menu](https://github.com/madruk20/Dragon-Bot/wiki/Roster)**.

---

### 📏 Auction Rules & Options
Click the **Auction Options** button to fine-tune your bidding restrictions.

| Option | Function |
| :--- | :--- |
| **Minimum Bid** | Sets the starting floor (e.g., items start at 3 DKP). |
| **Maximum Bid** | Sets a hard ceiling (e.g., no item can cost more than 25 DKP). |
| **Incremental Bid** | (Open Auctions Only) Players must outbid the lead by at least this much. |
| **Min. Attendance** | Blocks bidders who fall below your guild's attendance % requirement. |

---

### 💰 GDKP Mode
When **GDKP** is selected in the Game Menu, the bot shifts into "Gold DKP" mode:
* **Silent Auction Logic:** Unlike standard DKP, silent GDKP winners pay their **FULL** bid amount.
* **Pool Tracking:** Members can use `/pool` to see the total gold accumulated for the raid split.
* **Separate Database:** GDKP uses its own database for auctions and item tracking.  Refer to **[GDKP](https://github.com/madruk20/Dragon-Bot/wiki/GDKP)**
for more information.
---

### 🗄️ System & Navigation
* **Database Size:** Displays your current usage. The limit is **8MB**, which is more than enough for years of standard guild data.
* **Quick Tabs:** Use the buttons at the bottom to jump directly to the **Adjusts**, **Items**, **Events**, or **Roster** admin panels.

![Navigation Tabs](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/config_9.png)