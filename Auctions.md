# Command
`/auction <item name> <1-5 minutes>`

This command creates an auction displaying an item tooltip and bid buttons. The user enters the item name and the duration of the auction desired.  This command can only be executed if the user is in a voice channel.  Dragon Bot uses this voice channel to keep track of eligible bidders.  Anyone in the voice channel with the user when the command was executed will be eligible to bid on the auction.

Dragon Bot will accept partial item names and is case insensitive.  For convenience Dragon Bot also uses auto complete that the user can select instead of typing out the entire item name.  Some items may have the same name but different stats, and you can select the correct item by their item ID in the auto complete list.  If the item is not found the bot will display a default auction. 

The auction can have a time limit of **1-5** minutes.  For this example we are creating an auction using the item "Cloak of Flames" from the game Everquest with a duration of **3** minutes.  

> [!CAUTION]
> **Note that ONLY players that were in the voice channel when the auction was created will be eligible to bid on the item.  This is to prevent outside bidding.**


![Command](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/auction_1.png)


# Auction Window

Dragon Bot will create a category labeled "Dragon Bot Auctions" if it doesn't exist.  Under the category it will create a text channel with the item name. Dragon Bot will then create an auction in the text channel.  An item tooltip with bid buttons will be displayed.  Up to **15** auctions can be running at once, and bidders can switch between the text channels with the item they want to bid on.

For open auctions the auction header will update and display bids placed in real time. Dragon Bot will ignore any bids placed that are lower priority or lower bid than the current highest.
 
For silent auctions the auction header will display **"?????"** until the auction is over and the winner is declared.  If a bidder wishes to cancel their bid, they can click the **Cancel Bid** button.  Only one bid is allowed per item even if the bidder cancels their bid.

![Command](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/auction_2.png)

# Bid Window

When a user clicks the **Place Bid** button, a pop up window is displayed where the user can place their bid and bid priority.  

Dragon Bot will also accept numbers in k and m notation.  For example if you want to type 1000 in shorthand, you can type 1k.  This also works if you want to shorthand a million such as 1.5m.  Decimals only work with k and m notation, otherwise the bid must be a positive integer.

If any auction modifications exist such as minimum bid, maximum bid or attendance, Dragon Bot will notify the bidder if they violate these rules.  For convenience, these bid rules are displayed at the bottom of the auction item tooltip.

![Command](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/auction_4.png)

For silent auctions the bot will also give a notification on a successful bid via DM.

![Command](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/auction_7.png)

# Bid Priority

Auctions have 4 tiers of priority: **MAIN** > **BOX** > **RESMAIN** > **RESBOX**, with **MAIN** being the highest priority and **RESBOX** being the lowest.  If a higher priority bid is placed, other tiers below it will be unable to bid any further.  For example if a bidder is restricted due to being a new recruit, the admin can restrict them to only placing **RESMAIN** (restricted main) bids.  If that bidder placed a **RESMAIN** bid for **20 DKP**, and a different bidder placed a higher priority bid such as a **MAIN** bid for **12 DKP**, the **MAIN** bid will overwrite the **RESMAIN** bid despite being a lower bid. Leaving the bid type blank will automatically place a **MAIN** bid for convenience.

# Timer

The bot updates the auction time left status with the item tooltip.  A warning emoji appears next to the item channel name if the auction has **30** seconds or less time left.

If it is an open auction and a bidder places a bid within the last **15** seconds of an auction, the bot will extend the auction for another **30** seconds until no more bids are placed. This is to prevent last second sniping.

![Command](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/auction_3.png)

# Duplicate Bids (Silent Auctions Only)

If there are two or more highest bids at the end of a silent auction, Dragon Bot will random **1-1000** between the bidders.  The bidder with the highest roll will win the item and pay the full amount they bid. (Example: If three bidders bid **20 DKP**, and bidder 1 wins the roll, bidder 1 pays **20 DKP**).

# Declare Winner

When the auction timer runs out, the bot finds the highest bidder and declares the winner in the `auction-winners` text channel.  If the `auction-winners` text channel doesn't exist, Dragon Bot will create it under the `Dragon Bot Auctions` category.  The auction text channel created under the `Dragon Bot Auctions` category for the auction is deleted 30 seconds after declaring the winner.

> [!TIP]
> **Winners for open auctions pay the current highest bid.**
>
> **Winners for silent auctions pay second highest bid + 1 DKP, or 1 DKP if they were the only bidder.** 

![Command](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/auction_5.png)

![Command](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/auction_6.png)

# Insert Item and Write to Auction Log

If **DKP** is enabled the bot will automatically add the item to the **DKP** database and subtract the item **DKP** cost from the winner.  If any errors occurred inserting the item, it will also log them with the item in the auction-winners channel. 

If **Dual DKP** is enabled, Dragon Bot will subtract from the **BOX** **DKP** pool if a bidder wins with a **BOX** or **RESBOX** bid priority,  otherwise all items won are counted against a bidders **MAIN** **DKP** pool regardless of bid priority.