# Command

`/config > Adjusts tab`

![Command](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/adjust_1.png)

The adjustments menu allows you to change the following options:

- Character Adjustments
- Master Adjustments
- Change Date
- Browse other Admin Menus

# Character Adjustments

Character adjustments allow you to modify character **DKP** individually or as a group.  This is generally used to apply points bonuses (such as a sign on bonus) or apply points decay (to control inflation).

## Add Adjustment

To add an adjustment, select a character from the character menu and click the **Add Adjust** button.  A window will pop up where you can enter the adjustment name (limited to 15 characters), adjust value (integers only), and adjust type.  

- If the adjustment is for **MAIN** **DKP** pool only, leave the adjust type blank.  

- If it is an adjustment to the characters **BOX** **DKP** pool only, type **BOX**. 

- If it is an adjustment to both **DKP** pools, type **ALL**.  

- For negative adjustments, you will need to enter the number as a **negative** (for example, -15).

- Dragon Bot also accepts **percentage** entries.  Note that these are **ALWAYS** considered negative whether you enter it as a negative or not.  To enter a percentage adjustment type in the percent you want (1-100) followed by the % symbol (for example 10%).  Dragon Bot will then calculate the percentage of the characters dkp (rounded up) and enter the adjustment (Example: Player 1 has 100 **DKP**, admin creates a 10% adjustment, Player 1's newly adjusted **DKP** is now 90).

![Command](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/adjust_3.png)

## Delete Adjustment

Selecting a character from the character menu will bring up a list of adjustments for that character.  To delete an adjustment, select the adjustment from the list and click the **Delete Adjust** button.

![Command](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/adjust_2.png)

# Master Adjustments

Dragon Bot keeps a master record of all adjustments.  To view this list, select **Master Adjustments** from the **Character Menu** list.  

Adjustment records in the menu list are organized in the following order: 
`<adjust_description>-<dkp value>-<character name or all characters / adjustment type (**MAIN/BOX/ALL**)>-<date of adjustment>`. 
By default the bot will display the latest adjustments.


Adding an adjustment to **Master Adjustments** will apply the adjustment to *ALL* characters in the roster.  To delete a master adjustment, select the adjustment from the adjustments menu and click the **Delete Adjust** button.  This will delete the adjustment from the master record as well as any character adjustments tied to it.

![Command](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/adjust_5.png)

# Change Date

If you wish to look deeper into the database beyond the latest date, you can change the dates using the **Change Date** button. If you want to go back to default settings, you can set the month or day to **0**. If just a month and year is selected, Dragon Bot will bring up all results for that month. If just the year is selected, Dragon Bot will bring up the latest results for that year.

# Browse other Admin Menus

Click on the **Items**, **Events**, **Roster** or **Configuration** tabs to bring up their admin menus.

![Command](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/adjust_6.png)
