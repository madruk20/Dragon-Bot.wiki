# Command
`/backup`

This command displays the backup menu for your **currently selected DKP** database.  Dragon Bot automatically takes a snapshot of your **DKP** database every **12** hours.  It will save up to **20** copies (going back about **10** days).  It will only do this for the currently selected game, it will **NOT** save backups if the game is not your selected database, empty or a **GDKP** database.  

**Once 20 backups have been created, Dragon Bot will overwrite the oldest saved database with the newest backup.**

You can select a database from the drop down menu list to restore it, create up to **3** additional manual backups, or create a copy of your database to download.  Discord limits file upload size to **8 MB** without Nitro.  If your database is over **8 MB** Dragon Bot will not upload a copy of your database.

To create a manual save point, click the **Restore Point** button.  There are three total labelled **1-3**.  Clicking the button with a database selected will create a backup of that database.  If there is already a backup saved for that restore point button, the new backup will overwrite the old one.

When you restore a database, Dragon Bot will save your current database before overwriting it in case there is a mistake.  You can then select this restoration point from the top of the drop down menu list.  

**Note that any new actions that create a new restore point will overwrite the old one.**

Dragon Bot lists backups in this order:  **1** restore point, **3** manual backup points, **20** automatic saved states.