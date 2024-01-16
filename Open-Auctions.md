`/openbid <item_name> <duration in minutes>`

Open Auctions are a form of auction where bids are placed and updated in real time.  Players can see the current highest bid as its updated.  To start, enter the name of the item you want to put up for auction followed by the minimum length you want the auction to last (up to 5 minutes):

![Command](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/open_bids_1.jpg)

When the command is placed, the bot creates a new chat channel under the OpenBids category with the item name

![Command Window](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/open_bids_2.jpg)

From here players can then click on the chat channel to view the auction and place their bids.

![](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/open_bids_3.jpg)

![](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/open_bids_4.jpg)

The bot updates the time left at 30 second intervals.  If a bidder bids within the last 30 seconds of the auction, the auction is extended another 30 seconds.  



When no more bids are detected, the bot declares the winner and adds the item to the dkp database.





