# Getting Started

To enable GDKP, use the `/config menu` command to bring up the configuration menu.   

Here you can select GDKP from the game menu.  Once selected you can pick which auctioneer function you want to use by clicking on the Auction Toggle button.  Dragon Bot will then use that auctioneer to bring up item stats during auctions.

At the start of the event, use the `/roster add` command with everyone attending the event in the same voice channel as the admin.  This will add everyone and from there you can start the run and create auctions.

A few things change with GDKP enabled, notably with silent auctions it now charges the winner the full bid amount if they are the highest bidder.  Items are entered as a "pool" where the admin or members can use the `/item pool` command to bring up the current total and list of items won.  Alternatively using the `/dkp` command, you can also bring up the item pool from the Item List button.

Auctions are handled normally with players placing bids and Dragon Bot will declare the winner.  Dragon Bot will not enforce any checks on the bids placed other than making sure they are integers.  At the end of the run, you can refer to the `/item pool` command to see the pool total and split amongst the participants. 

If there are any mistakes with bids or items you can handle them normally using the `/item menu` command.

Finally you can reset the GDKP database by going to the `/roster menu`, selecting All Characters, and clicking the Delete Character button.  This clears the entire database for a new run.

**MAKE SURE YOU ARE STILL ON THE GDKP DATABASE BEFORE YOU DO THIS.**