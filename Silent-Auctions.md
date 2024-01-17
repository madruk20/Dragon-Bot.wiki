# Command
`/silentbid <item name> <duration in minutes>`

Silent Auctions are a form of auction where bidders place one bid on the item in secret.  The highest bidder is declared the winner when the auction ends.  Winners pay second highest bid + 1, or 1 point if they were the only bidder (this can be changed in the configuration).  To start a silent auction, enter the name of the item you want to put up for auction followed by the minimum duration you want the auction to last (up to 5 minutes):

![Command](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/silent_bids_1.jpg)

This command has to be executed while in a voice channel.  Anyone in the voice channel with the admin are added to the qualified members list to bid. Dragon Bot uses bidder discord ids to keep track of bidding and prevent outside bidders.   

- **If DKP is enabled and the bidder is not in the DKP database, they will be unable to bid.**  

- **Anyone that was not in the voice channel when the auction was created will be unable to bid.**

# Auction Window

The bot will then create the auction in the text channel the admin executed the command.  Here an embed is displayed with the item stats and current bid information. The footer displays any options such as minimum bid, maximum bid, and attendance requirements if DKP is enabled. From here bidders can then click the Place Bid button to enter their bids.  If a bidder wishes to cancel their bid before the auction ends, they can click the Cancel Bid button.

![Auction Window](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/silent_bids_2.jpg)