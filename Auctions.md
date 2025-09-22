# Command
`/auction <item name> <1-5 minutes>`

This command will create either an open or silent auction in a created category labeled "Dragon Bot Auctions".  Under the category it will create a text channel with the item name.  The auction can have a time limit of 1-5 minutes.  For this example we are using the item from Everquest "Cloak of Flames" with a duration of 3 minutes.

*pic of using command*

# Auction Window

An item tooltip is displayed with the item stats and current bid information.  If the auction is silent the auction header will display ???? until the auction is over and the winner is declared.  Open auctions will display bids placed in real time.  For silent auctions, if a user wishes to cancel their bid placed, they can click the Cancel Bid button.  Note that for silent bids only one bid is allowed per item even if the user cancels their bid.

*pic of silent auction*     *pic of open auction*

# Bid Window

When a user clicks the Place Bid button, a pop up window is displayed where the user can place their bid and bid priority.  Dragon Bot will also accept numbers in k and m notation.  For example if you want to type 1000 in shorthand, you can type 1k.  This also works if you want to shorthand a million such as 1.5m.  Decimals only work with k and m notation, otherwise the bid must be a positive integer.

*pic of bid window*

# Bid Priority

Auctions have 4 tiers of priority: **MAIN** > **BOX** > **RESMAIN** > **RESBOX**, with **MAIN** being the highest priority and **RESBOX** being the lowest.  If a higher priority bid is placed, other tiers below it will be unable to bid any further.  For example if someone was restricted due to being a new recruit, the admin can restrict them to only placing **RESMAIN** bids.  If that player placed a **RESMAIN** bid, and a different player placed a higher priority bid such as a **MAIN** bid, the new higher priority bid will erase the lower priority bid and become the new highest bid.  If you don't have box DKP enabled for your guild, you can ignore the **BOX** and **RESBOX** tiers and only use **MAIN** and **RESMAIN**. Leaving the bid type blank will automatically place a **MAIN** bid for convenience.

# Timer

The bot updates the time left at 30 second intervals.  If the auction is an open bid and a user places a bid within the last 15 seconds of an auction, the bot will extend the auction for another 15 seconds until no more bids are placed. A warning emoji appears in the item channel name if the auction has 30 seconds or less left.

*pic of warning timer auction*

# Duplicate Bids (Silent Auctions Only)

If there are two or more highest bids during a silent auction, Dragon Bot will random 1-1000 between the bidders.  The bidder with the highest roll will win the item and pay the full amount they bid. (Example: If three players bid 20 DKP, and player 1 wins the roll, player 1 pays 20 DKP).

# Declare Winner

When the auction timer runs out, the bot finds the highest bidder and declares the winner in the auction-winners channel.  Winners for silent auctions pay second highest bid + 1, or 1 point if they were the only bidder.  If the auction-winners text channel doesn't exist, Dragon Bot will create it. 

*pic of declared winner channel*

# Insert Item and Write to Auction Log

If DKP is enabled the bot will automatically add the item to the DKP database.  If any errors occurred inserting the item, it will also log them with the item in the auction-winners channel. 

*pic of error adding item*
