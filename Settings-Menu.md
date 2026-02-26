# Command

`/config` and select the `Settings` sub menu

![Command](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/config_1.png)

The configuration menu allows you to change the following options:

- Change Games
- Change Time Zone
- Auctioneer Type
- Auction Type
- Enforce DKP Checks
- Toggle DKP
- Dual DKP
- Set Secondary Admin Role
- Minimum Bid
- Maximum Bid
- Incremental Bid (open auctions only)
- Minimum Attendance
- Browse other Admin menus

# Select a Game

Select a game from the 'Select a Game' drop down menu list. Each game has its own database to store character records.  Information from one game to another is not transferred.  If a game is not in the menu list, you can select the **Default** option and Dragon Bot will create default auctions.

Select **GDKP** if you want to create a **GDKP** run.  Once selected, you can click the auctioneer toggle button to scroll through the different item tooltips available for the game you want to do a **GDKP** run.

**GDKP** rules are slightly different during silent auctions.  Bidders pay the **FULL** amount of the highest bid when they win a silent auction.  A member of the **GDKP** run can use the `/pool` command to see the current total pool of items won and the total value to split.

![Command](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/config_2.png)

# Select a Time Zone

You can change the time zone Dragon Bot uses for events and auctions.  Select a time zone from the `Select a Time Zone` drop down menu list.  All timestamps will be converted to the new time zone.

![Command](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/config_3.png)

# Change Auctioneer Type

Dragon Bot will create an item tooltip depending on the game selected to show item stats during auctions.  Here you can click the **Auctioneer Type** button to change the `Select a Game` menu list into the `Select an Auctioneer` menu list.  Selecting a game from the menu list will change the item database Dragon Bot uses to create item tooltips.  Note that if you switch to a game and it has an auctioneer function already available, it will automatically switch to the correct auctioneer.  You can switch back to the game menu list by clicking the `Game Type` button.

![Command](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/config_4.png)

# Change Auction Type

Click the **Auction Type** button to switch between open or silent auctions. 

Silent auctions will not display the winner until the auction is over and only allows 1 bid per person.  Winners will pay the second highest bid + 1 **DKP**.  If there was only one bid, the winner will pay 1 **DKP**.  If there are duplicate bids, Dragon Bot will random 1-1000 between the bidders and the highest roll wins the item.

Open auctions will display the current top bidder in real time.  Winners pay the current top bid after the auction is over.

![Command](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/config_12.png)

# Enforce DKP Checks

If you want Dragon Bot to check if a character has the required **DKP** before allowing a bid to pass through, enable this option by clicking the **Check DKP** button.  If this is not checked Dragon Bot allows any bid regardless of character **DKP** (minimum, incremental and maximum bids still apply if enabled).

![Command](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/config_5.png)

# Enable/Disable DKP

Click the **Enable/Disable DKP** button to enable/disable **DKP**.  If it is enabled, Dragon Bot will automatically add items and calculate character **DKP** after an auction ends.

![Command](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/config_6.png)

# Dual DKP

Click the **Dual DKP** button to enable an additional **DKP** pool for every character in the roster.  When the `event` command is used **DKP** credit will be given to both pools.  During auctions if a player bids **BOX** or **RESBOX**, it will be subtracted from their secondary **BOX** **DKP** pool.  **MAIN** and **RESMAIN** bids will be subtracted from the primary **MAIN** **DKP** pool.

![Command](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/config_7.png)

# Auction Options

Click the **Auction Options** button to display a menu for changing rules during an auction.

## Minimum Bid

Set a minimum floor on bids.  If the minimum bid is set to 10, Dragon Bot will not accept bids that aren't 10 or greater for the first initial bid on an item.

## Maximum Bid

Set a ceiling allowed on bids.  If the maximum bid is set to 20, dragon bot will not accept bids greater than 20 on an item.

## Incremental Bid (Open Auctions Only)

Set bid increments.  If the incremental bid is set to 5, Dragon Bot will only accept new bids that are 5 or greater than the current bid.

## Minimum Attendance

Set a minimum attendance.  If the minimum attendance is set to 70%, Dragon Bot will only accept bidders that have 70% attendance or higher.
 
## Admin Role

Set an additional admin role for all admin commands using this option.  By default Dragon Bot will only allow the server owner to use admin commands.  Enter the ID of the role you want applied and Dragon Bot will allow this role to use admin commands.  You can find the ID of a role by going to Discord server settings, select Role, click on the **"..."** button next to the desired role and select **Copy Role ID**.  Set to "**None**" if you only want the server owner to use admin commands.

![Command](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/config_10.png)


# Database Size

DB Size displays the current size of the game database selected and its limit in bytes (**8 MB**).  The maximum size allowed should never be reached given normal use.

![Command](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/config_11.png)

# Browse other Admin Menus

Click on the **Adjusts**, **Items**, **Events** or **Roster** tabs to bring up their admin menus.

![Command](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/config_9.png)