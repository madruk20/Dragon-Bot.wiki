# 💰 Running Auctions

Dragon Bot eliminates manual loot tracking by automating the entire auction process. Once an administrator starts an auction, the bot takes over—processing bids, declaring winners, and instantly syncing costs to your DKP database so you can stay focused on the event.

---

### ⚖️ Supported Auction Types

Dragon Bot offers two distinct auction modes:

* **🤫 Silent Auctions:** Bids are hidden until the timer expires. Players are allowed only **one bid per item**, and the winner is declared only after the auction ends. This mode is ideal for blind-bid systems.

* **📢 Open Auctions:** Bids are updated in real-time, allowing players to react and outbid one another. The current highest bidder is displayed throughout the process, and **multiple bids** are permitted.

---

### 🤫 Silent vs. 📢 Open Auctions
Open and Silent auctions follow different rules for certain features:
| Feature | 📢 Open Auction | 🤫 Silent Auction |
| :--- | :--- | :--- |
| **Visibility** | Real-time updates in the auction header. | Displays `?????` in the auction header until the auction is ended. |
| **Cancel Bid** | Not available. | Available via **Cancel Bid** button.  Only one bid allowed per auction. |
| **Winner Pays** | The current **highest** bid amount. | **Second highest bid + 1**, or **1** if there is only one bidder (can be changed in settings with minimum bid). |
| **Tie-Breakers** | N/A (Last bidder wins). | Automatic **1-1000 random roll** between duplicate bidders. Winner pays the **highest bid**. |

---

> [!TIP]
> You can toggle between 📢 **Open** and 🤫 **Silent** auction modes at any time in the **[Settings Menu](https://github.com/madruk20/Dragon-Bot/wiki/Settings-Menu)**.

---

### 🚀 Starting an Auction
Use the following slash command while you are in a **Voice Channel** to create an auction:
`/auction <item_name> <duration>`

* **Item Lookup:** Dragon Bot uses case-insensitive partial matching and auto-complete to find the correct item name. 
* **Item IDs:** For items with the same name but different stats, you can select the correct item from its **Item ID** using the auto-complete feature.
* **Duration:** Auction duration can be from **1 to 5 minutes**.
* **Bidding Pool:** Only players present in your **Voice Channel** at the moment the command is run are eligible to bid.  This is to prevent outside bidding.

![Command](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/auction_1.png) 

---

### 🏛️ The Auction Window
Dragon Bot automates the auction using its own categories and channels to keep your main channels clean:
1. **Category:** Creates a `Dragon Bot Auctions` category if it doesn't exist.
2. **Temporary Channels:** Creates a dedicated text channel for *each* auction using the `item name` (up to **15** concurrent auctions) under the category.
3. **Create Auction:** Creates an `auction embed` with an auction header, item tooltip and bid buttons in the text channel and begins the auction timer countdown.
4. **Automatic Cleanup:** These text channels are deleted **30** seconds after an auction is ended.

![Command](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/auction_2.png) 

---

### ⚖️ Placing a Bid
Dragon Bot uses a tiered priority system for bidding. **A higher priority tier always wins over a lower tier, regardless of the DKP amount.**
Clicking the **Place Bid** button brings up a bid window where the bidder can place their bid and bid priority:

| Priority Tier | Description |
| :--- | :--- |
| **MAIN** | Primary characters (Highest Priority). |
| **BOX** | Alt/Box characters. |
| **RESMAIN** | Restricted Main (e.g., Recruits/Trials). |
| **RESBOX** | Restricted Alt (Lowest Priority). |

* **Bidder Stats:** The bid window will display the players current **DKP** pools as well as **attendance**, if applicable.
* **The Overwrite Rule:** If a **MAIN** bids **10 DKP** and a **RESMAIN** bids **50 DKP**, the **MAIN** bid wins.
* **Smart Input:** Leaving the bid priority blank in the bid window defaults to **MAIN**.
* **Shorthand:** Use `k` and `m` (e.g., `1.5k` for 1500, `1m` for 1,000,000).
* **Notifications:** If any auction modifications exist such as **minimum bid**, **maximum bid** or **attendance**, Dragon Bot will notify the bidder via **DM** _once_ if they violate these rules.  These bid rules are displayed at the bottom of the `auction embed`. Any bids placed violating bid rules will be rejected.

![Command](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/auction_3.png) 

---

> [!NOTE]
> **Running without DKP:**
> If **DKP** or **Enforce DKP Checks** is **disabled** in your **[Settings Menu](https://github.com/madruk20/Dragon-Bot/wiki/Settings-Menu)**, the bot will <u>**not**</u> check a player's **DKP** balance during bidding. However, it will still enforce any active bid rules such as **minimum bid**, **maximum bid**, or **minimum attendance**.

---

### 📩 Bid Feedback & Validation

Depending on the auction type, Dragon Bot provides different feedback to ensure your bid is valid:

* **🤫 Silent Auctions:** Because your bid is hidden from the public, the bot will send you a **Direct Message (DM)** to confirm your bid was successfully recorded.

* **📢 Open Auctions:** The bot automatically filters invalid bids. It will ignore any bids that are of a **lower priority tier** or are **equal to/lower than** the current leading bid.  If the bid is accepted the new **highest bid**, **name of the bidder** and **bid priority** will be displayed in the auction header.

---

> [!TIP]
> **Check your DMs!**
> Ensure you have "Allow Direct Messages from server members" enabled in your Discord Privacy Settings to receive bid confirmations or warnings.
>
> ![Silent Bid Confirmation](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/auction_7.png)

---

### ⏱️ Timer & Sniper Protection
During the auction, Dragon Bot displays the time left and will give the following warnings:
* **Yellow Alert:** A ⚠️ emoji appears by the channel name when **< 30s** remain for an auction.
* **Anti-Sniping:** In 📢 **Open Auctions**, any bid placed in the final **15 seconds** extends the timer by another **30 seconds**. This continues until bidding stops.

![Command](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/auction_4.png) 

---

### 🏆 Winning & Automation
When the auction is over, the bot performs the following:
1. **Update Auction Status:** Updates the text channel to display a ✅ for a winning auction, and ❌ if there were no bidders.  Silent Auctions display the winner if any in the auction header.
2. **Declaration:** Logs the winner in the `#auction-winners` channel, or logs there were no bids.
3. **Database Update:** If **DKP** is **enabled**, it automatically deducts the item cost from the player's relevant **DKP** pool and adds the item to the players item list.
4. **Dual DKP:** If **enabled**, Dragon Bot will subtract from the **BOX DKP** pool if a bidder wins with a **BOX** or **RESBOX** bid priority,  otherwise all items won are counted against a bidders **MAIN DKP** pool regardless of bid priority.
5. **Error Logging:** Any database issues are flagged directly in the winner's post for Admin review.
6. **Archive:** Creates an archive of the auction that can be viewed using the `/archive` command in case of disputes.

![Winner Declaration](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/auction_5.png)

![Command](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/auction_6.png) 

---

### 🔧 Handling Mistakes & Manual Edits

Automation is great until someone bids on the wrong item or a winner is declared in error. If you need to manually intervene after an auction has closed:

* **To Remove an Item:** If an item was assigned to the wrong player, use the **[Items Menu](https://github.com/madruk20/Dragon-Bot/wiki/Items)** to delete the entry. This will automatically refund the **DKP** to the player.
* **To Add an Item:** If you need to award an item without running a full auction, the **[Items Menu](https://github.com/madruk20/Dragon-Bot/wiki/Items)** allows you to manually insert an item record for any player.  Alternatively, for quickly adding an item without referencing the menu you can also use the `/add item <item_name> <value> <character_name> <pool>` command.
* **DKP Corrections:** For simple point adjustments unrelated to a specific item, refer to the **[Adjustments Menu](https://github.com/madruk20/Dragon-Bot/wiki/Adjustments)**.