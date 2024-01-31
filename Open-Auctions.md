# Command
`/openbid <item name> <duration in minutes>`

Open Auctions are a form of auction where bids are placed and updated in real time.  Players can see the current highest bid as its updated.  To start an open auction, enter the name of the item you want to put up for auction followed by the minimum duration you want the auction to last (up to 5 minutes):

![Command](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/open_bids_1.jpg)

This command can only be executed while in a voice channel.  Anyone in the voice channel with the admin when the command was executed are added to the qualified members list to bid.  Dragon Bot uses bidder discord ids to keep track of bidding and prevent outside bidders.   

- **Anyone that was not in the voice channel when the auction was created will be unable to bid.**  

### A Note for Everquest TLP's

Since Everquest likes to have 400 different items of the same name alot, the best I could work out was to put a parameter &level=(level) to limit the item search results to something reasonable.  If you want to be a real stickler about having the right item show up for auctions, you can add this parameter to the end of the item (for example `/openbid "cloak of flames&level=50" 1`).


When the command is placed, the bot creates a new text channel under the OpenBids category with the item name:

![Command Window](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/open_bids_2.jpg)

# Auction Window

An embed is displayed with the item stats and current bid information.  The footer displays any options such as minimum bid, maximum bid, and attendance requirements if DKP is enabled.  From here bidders can then click on the text channel with the item name to view the auction and click the Place Bid button to enter their bids.

![](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/open_bids_3.jpg)

# Bid Window

Dragon Bot will also accept numbers in k and m notation.  For example if you want to type 1000 in shorthand, you can type 1k.  This also works if you want to shorthand a million such as 1.5m.  Decimals only work with k and m notation, otherwise the bid must be a positive integer.

![](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/open_bids_4.jpg)

# Bid Priority

Auctions have 4 tiers of priority: **MAIN** > **BOX** > **RESMAIN** > **RESBOX**, with **MAIN** being the highest priority and **RESBOX** being the lowest.  If a higher priority bid is placed, other tiers below it will be unable to bid any further.  For example if someone was restricted due to their attendance or a new recruit, the admin can restrict them to only placing **RESMAIN** bids.  If that player placed a **RESMAIN** bid, and a different player placed a higher priority bid such as a **MAIN** bid, the new higher priority bid will erase the lower priority bid and become the new highest bid.  If you don't have box DKP enabled for your guild, you can ignore the **BOX** and **RESBOX** tiers and only use **MAIN** and **RESMAIN**. Leaving the bid type blank will automatically place a **MAIN** bid for convenience.

# New Highest Bid Placed

Here if Dragon Bot has DKP enabled it will check for options such as minimum bid, maximum bid, minimum attendance, and if the player has the DKP for their bid.  If the bid is rejected for these reasons it will notify the bidder.  If the bid is accepted and currently the highest, the auction will update with the new bidder, bid value, and bid type.  

![](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/open_bids_5.jpg)

# Timer Extension

The bot updates the time left at 30 second intervals.  If a bidder bids within the last 30 seconds of the auction, the auction is extended another 30 seconds.

![](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/open_bids_6.jpg)

# Declare Winner

When no more bids are detected and the timer runs out, the bot declares the winner.  The text channel the auction was created in will delete itself 30 seconds after the auction ends.

![](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/open_bids_7.jpg)

# Insert Item and Write to Auction Log

Finally the bot will send a message to the auction winners channel declaring the winner.  This is in case anyone missed the first announcement before the auction window was closed and also makes it easy for the admin to add items to characters in case something went wrong.  If DKP is enabled the bot will automatically add the item to the DKP database.  If any errors occurred inserting the item, it will also state them here.  If either the OpenBids category or auction-winners text channel doesn't exist, Dragon Bot will create them.

![](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/open_bids_8.jpg)