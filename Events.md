# Events

`/event <event name> <event value>`

This will create an event, or dkp 'tick' to all players in the users voice channel.  You must be in a voice channel to execute this command.  Everyone in the channel that is part of the roster will have the event added to their character.  To create an event, enter the name of the event and the event value.

![Command](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/event_1.png)

Dragon Bot will send a confirmation window with all the members given credit listed. Inactive members or members not in the roster will not be given credit.

![Command](https://github.com/madruk20/Dragon-Bot/blob/main/github%20images/event_2.png)


The Add Event Command:

`/add event <event_id>`

This command is useful if a player missed the event tick or you are running split raids in different channels.  The admin can create the initial event using the `/event <event name> <event value>` command, and then add members to it using the `/add event <event_id>` command without triggering another attendance event.  The event ID is given from the initial confirmation message and can also be retrieved from the Events Menu.  Players can also be added or removed from events in the Events Menu.