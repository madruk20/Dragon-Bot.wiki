# 🏁 Getting Started with Dragon Bot

Dragon Bot is a comprehensive points system manager for MMORPGs like *EverQuest* and *World of Warcraft*. It handles auctions, events, and point tracking entirely within Discord—no external website required.

---

### 👋 1. Initialization
When Dragon Bot first joins your server, DKP features are **disabled** by default. To begin setup:

1. Type `/config` in any text channel.
2. Select the 💻 **Settings** menu from the dropdown.

![Initial Setup](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/getting_started_1.png)

![Initial Setup](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/getting_started_2.png)

### 🎮 2. Configure Your Game
Inside the Settings menu, you need to define how the bot interacts with your specific game:

---

> [!TIP]
> **Only using the Auction System?**
> If you only want to use Dragon Bot for running auctions and do not need the points/DKP management system, you only need to **Select a Game** and a **Timezone**. Leave DKP **disabled** and refer to **[Auctions](https://github.com/madruk20/Dragon-Bot/wiki/Auctions)** for creating auctions.  

---

* **Select a Game:** Select a game from the `Select a Game` menu drop down list.  This will create your guild database and populate it with the default classes for the game.  Dragon Bot will also automatically choose the correct auctioneer that displays item stats during auctions if available.  
* **Custom Games:** If your game isn't listed, choose **Default**; you can manually create classes later in the **[Roster Menu](https://github.com/madruk20/Dragon-Bot/wiki/Roster)**.
* **Timezone:** Select a timezone from the `Select a Time Zone` dropdown. All auction and event timestamps will sync to this setting.
* **Enable DKP:** Once your auction rules (min/max/inc bids, attendance) are set, click the **Enable DKP** button to activate the bot's core features.  Refer to the **[Settings Menu](https://github.com/madruk20/Dragon-Bot/wiki/Settings-Menu)** for more in depth information.

![Initial Setup](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/getting_started_3.png)

### 👥 3. Create Your Roster
Once the game is configured, you need to add your members. Dragon Bot makes this easy by pulling from voice channels.

1. Gather your guild members into a **Voice Channel**.
2. Execute the `/recruit` command.
3. The bot will scan the channel for eligible members and add everyone using their **Discord Nickname** with a default class.

![Recruit Command](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/recruit_1.png)

![Recruit Command](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/recruit_2.png)

---

> [!CAUTION]
> Ensure everyone has their desired character name as their Discord Nickname **BEFORE** running `/recruit`.

---

### 🛠️ 4. Fine-Tuning
If you need to change a member's class or name after recruiting:
* Use `/config` ➡️ **Roster Menu**.

---

**Next Steps:**
* 💰 Learn how to run your first **[Auction](https://github.com/madruk20/Dragon-Bot/wiki/Auctions)**.
* 📅 Create your first **[Event](https://github.com/madruk20/Dragon-Bot/wiki/Events)**.