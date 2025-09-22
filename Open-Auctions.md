# Command
`/auction <item name> <1-5>`

This will create an auction for players to bid.  Auctions are limited to 1-5 minute durations.  If the category "Dragon Bot Auctions" does not exist, Dragon Bot will create it.  The auctions are placed in the Dragon Bot Auctions category as text channels using the item name.  Click on an auction text channel to view the current auction running.  For these examples we are using the item "Cloak of Flames" from the MMO Everquest with a duration of 3 minutes.

The auction command can only be executed while in a voice channel. Anyone in the voice channel with the admin when the command was executed are added to the qualified members list to bid. Dragon Bot uses bidder discord ids to keep track of bidding and prevent outside bidders.

- **Note that anyone that was not in the voice channel when the auction was created will be unable to bid.**

*pic of command issued*

# Auction Window

A tooltip is displayed with the item stats and bid buttons.  From here bidders can then click the Place Bid button to enter their bids.  For silent auctions If a bidder wishes to cancel their bid before the auction ends, they can click the Cancel Bid button.  Note that players can only bid once in silent auctions, even if they cancel their bid.

*pic of silent auction*  *pic of open auction*

# Bid Window

In the bid window players can place their bid and bid priority.  Dragon Bot will also accept numbers in k and m notation.  For example if you want to type 1000 in shorthand, you can type 1k.  This also works if you want to shorthand a million and a half such as 1.5m.  Decimals only work with k and m notation, otherwise the bid must be a positive integer.

*pic of bid window*

# Bid Priority

Auctions have 4 tiers of priority: **MAIN** > **BOX** > **RESMAIN** > **RESBOX**, with **MAIN** being the highest priority and **RESBOX** being the lowest.  If a higher priority bid is placed, other tiers below it will be unable to bid any further.  For example if someone was restricted due to their attendance or a new recruit, the admin can restrict them to only placing **RESMAIN** bids.  If that player placed a **RESMAIN** bid, and a different player placed a higher priority bid such as a **MAIN** bid, the new higher priority bid will erase the lower priority bid and become the new highest bid.  If you don't have box DKP enabled for your guild, you can ignore the **BOX** and **RESBOX** tiers and only use **MAIN** and **RESMAIN**. Leaving the bid type blank will automatically place a **MAIN** bid for convenience.

# Timer

The bot updates the auction time left at 30 second intervals.  A warning emoji next to the item text channel name is displayed if the auction has 30 seconds or less before the auction ends.  For open auctions if a bid is placed within the last 15 seconds of an auction, Dragon Bot will extend the auction another 15 seconds to give players time to respond.  If no other bids are placed after 15 seconds, Dragon Bot will end the auction.

*pic of auction timer warning*

# Duplicate Bids

If there are two or more highest bids, Dragon Bot will random 1-1000 between the bidders.  The bidder with the highest roll will win the item and pay the amount they bid (Example if there were 3 players that bid 20 DKP and Player 1 rolled the highest, Player 1 will pay 20 DKP for the item).

# Declare Winner

When the auction timer runs out, the bot finds the highest bidder and declares the winner in the auction-winners channel.  If the channel does not exist Dragon Bot will create it. 

For silent auctions winners pay second highest bid + 1 DKP (Example: Player 1 bid 20 DKP, Player 2 bid 15 DKP.  Player 1 will win the item for 16 DKP).  If only one player bid on the item that player will only pay 1 DKP regardless of their bid (Example: Player 1 was the only bid at 20 DKP, so will only pay 1 DKP).

# Insert Item and Write to Auction Log

Finally the bot will send a message to the auction-winners channel declaring the winner.  This is in case anyone missed the first announcement before the auction window was closed and also makes it easy for the admin to add items to characters in case something went wrong.  If DKP is enabled the bot will automatically add the item to the DKP database.  If any errors occurred inserting the item, it will also state them here.