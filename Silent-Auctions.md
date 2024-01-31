# Command
`/silentbid <item name> <duration in minutes>`

Silent Auctions are a form of auction where bidders place one bid on the item in secret.  Once the auction ends, Dragon Bot will find the highest bidder and declare the winner.  To start a silent auction, enter the name of the item you want to put up for auction followed by the duration you want the auction to last (up to 5 minutes):

![Command](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/silent_bids_1.jpg)

This command can only be executed while in a voice channel. Anyone in the voice channel with the admin when the command was executed are added to the qualified members list to bid. Dragon Bot uses bidder discord ids to keep track of bidding and prevent outside bidders.

- **Anyone that was not in the voice channel when the auction was created will be unable to bid.**

### A Note for Everquest TLP's

Since Everquest likes to have 400 different items of the same name, the best solution I could work out was to put a parameter &level=(level) to limit the item search results to something reasonable.  Most items of the same name have different required levels so you can use this to sort them out.  If you want to be a real stickler about having the right item show up for auctions, you can add this parameter to the end of the item (for example `/silentbid "cloak of flames&level=50" 1`).


# Auction Window

An embed is displayed with the item stats and current bid information. The footer displays any options such as minimum bid, maximum bid, and attendance requirements if DKP is enabled. From here bidders can then click the Place Bid button to enter their bids.  If a bidder wishes to cancel their bid before the auction ends, they can click the Cancel Bid button.

![Auction Window](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/silent_bids_2.jpg)

# Bid Window

Dragon Bot will also accept numbers in k and m notation.  For example if you want to type 1000 in shorthand, you can type 1k.  This also works if you want to shorthand a million such as 1.5m.  Decimals only work with k and m notation, otherwise the bid must be a positive integer.

![](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/silent_bids_3.jpg)

# Bid Priority

Auctions have 4 tiers of priority: **MAIN** > **BOX** > **RESMAIN** > **RESBOX**, with **MAIN** being the highest priority and **RESBOX** being the lowest.  If a higher priority bid is placed, other tiers below it will be unable to bid any further.  For example if someone was restricted due to their attendance or a new recruit, the admin can restrict them to only placing **RESMAIN** bids.  If that player placed a **RESMAIN** bid, and a different player placed a higher priority bid such as a **MAIN** bid, the new higher priority bid will erase the lower priority bid and become the new highest bid.  If you don't have box DKP enabled for your guild, you can ignore the **BOX** and **RESBOX** tiers and only use **MAIN** and **RESMAIN**. Leaving the bid type blank will automatically place a **MAIN** bid for convenience.

# Timer

The bot updates the time left at 30 second intervals.

![](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/silent_bids_4.jpg)

# Duplicate Bids

If there are two or more highest bids, Dragon Bot will random 1-1000 between the bidders.  The bidder with the highest roll will win the item and pay the amount they bid.

# Declare Winner

When the auction timer runs out, the bot finds the highest bidder and declares the winner.  By default winners pay second highest bid + 1, or 1 point if they were the only bidder (this can be changed in the configuration).

![](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/silent_bids_5.jpg)

# Insert Item and Write to Auction Log

Finally the bot will send a message to the auction winners channel declaring the winner.  This is in case anyone missed the first announcement before the auction window was closed and also makes it easy for the admin to add items to characters in case something went wrong.  If DKP is enabled the bot will automatically add the item to the DKP database.  If any errors occurred inserting the item, it will also state them here. If the auction-winners text channel doesn't exist, Dragon Bot will create it. 

![](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/silent_bids_6.jpg)