# Getting Started

To enable GDKP, use the `/config` command and select the `Settings` sub menu.   

Here you can select **GDKP** from the `Select a Game` menu drop down list.  Once selected you can pick which auctioneer function you want to use by clicking on the **Auction Type** button and selecting the auctioneer from the `Select an Auctioneer` menu list.  Dragon Bot will then use that auctioneer to create item tooltips during auctions.

At the start of the event, use the `/recruit` command with everyone attending the event in the same voice channel as the admin.  This will add everyone and from there you can start the run and create auctions.

A few things change with **GDKP** enabled, notably with silent auctions it now charges the winner the full bid amount if they are the highest bidder.  The admin or members can use the `/pool` command to bring up the current total and list of items won.  Alternatively, using the `/dkp` command you can also bring up the item pool from by clicking **Item List** button and selecting **Item Pool** from the `Select an Item` drop down menu list.

Auctions are handled normally with players placing bids and Dragon Bot will declare the winner.  Dragon Bot will not check bidder **DKP** as it is assumed bidders are using game currency and not **DKP**.  At the end of the run, you can use the `/pool` command to see the current pool total and item list.

If there are any mistakes with bids or items you can handle them normally using the `/config` command and browsing the relevant sub menu.

Finally you can reset the **GDKP** database by using the `/config` command and selecting the `Roster` sub menu.  Select **All Characters** from the `Select a Character` drop down menu list and click the **Delete Character** button.  This clears the entire database for a new run.

**MAKE SURE YOU STILL HAVE THE GDKP DATABASE SELECTED IN THE SETTINGS MENU BEFORE YOU CLEAR THE ROSTER.**