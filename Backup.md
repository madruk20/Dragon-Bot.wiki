# Command
`/backup`

This command displays the backup menu for your **currently selected DKP** database.  Dragon Bot takes a snapshot of your **DKP** database every **12** hours.  It will save up to **20** copies (going back about **10** days).  It will only do this for the currently selected game, it will **NOT** save backups for a game that is not your selected database.  You can select a database from the drop down menu list to restore it, create up to **3** additional manual backups, or create a copy of your database to download.  Discord limits file sizes to **8 MB** without Nitro.  If your database is over **8 MB** Dragon Bot will not upload a copy of your database.

When you restore a database, Dragon Bot will save your current database before overwriting it in case there is a mistake.  You can then select this restoration point from the top of the drop down menu list.  

Dragon Bot lists backups in this order:  **1** restore point, **3** manual backup points, **20** automatic saved states.