
# Basic In-Game Commands

The following is a list of "default" commands that should be available on all servers built off Nexus Forever code. Different servers may have some commands that are unique to them.  

Commands are listed in **bold**. Associated subcommands are listed in _italic_. 

***

* **!help** -- Brings up a list (with brief descriptions) of all commands available to you on the server.

***

* **!account** -- Brings up a list of commands available for account management.     
* _create [email] [password]_ -- Creates a new account with the specified email/username and password. 
* _delete [email]_ -- Deletes and existing account with the specified email/username.

***

* **!generic** -- A command used for specific account unlocks.
* _unlock [genericUnlockEntryId]_ -- Generates a single unlock according to its ID.
* _unlockall_ -- Unlocks all entries for that type. (NOTE: The only one available currently is !generic unlockall 1, which unlocks all dyes for the holodwardrobe).
* _list_ -- Generates a list of all individual entries with ID number (all dyes). 

***

* **!go** -- Teleports you to a location according to zone name (example: !go thayd).

***

* **!house** -- Handles all subcommands related to housing.
* _teleport_ -- Teleports you to your personal skyplot.
* _teleport [name]_ -- Teleports you to the skyplot of the specified character name. 
* _decoradd [decorID] [quantity]_ -- Adds decor directly to your crate (quantity is optional).
* _decorlookup [name]_ -- Returns a list of decor IDs that match the supplied term (example: !house decorlookup lamp).

> TIP: The [Katia Builder Toolkit](https://www.curseforge.com/wildstar/ws-addons/katia-builder-toolkit) addon has a 'decor shopper' function that is a convenient way to look up decor ID. Note that decor ID is different from item ID. An item you can put in your bag will have a different ID from the item that appears in your crate!

***

* **!item** -- Handles all subcommands related to in-game items.
* _add [itemid] [quantity]_ -- Adds a specific item in a specific quantity to your inventory.

> TIP: The [Galaxy Library](https://www.curseforge.com/wildstar/ws-addons/galaxy-library) addon is a helpful way to look up item IDs while in-game. The jabbithole website is also a good online source. 

***

**!loc** or **!location** -- Returns your current coordinates. Useful for bug reports. 

***

* **!path** -- Handles all subcommands related to player paths (Soldier, Settler, Scientist, Explorer).
* _activate [pathID]_ -- Activates the specified path. You must do this before unlocking a path.
* _unlock [pathID]_ -- Unlocks the path and adds it to the current character.
* _addxp [XP]_ -- Adds the specified amount of XP for the player's active path.

> TIP: The pathIDs are as follows: Soldier - 0, Settler - 1, Scientist - 2, Explorer - 3

> TIP: You won't see any rewards/abilities for your path until you add XP. The total XP required to max out a path is approximately 50,000. 

***

**!pet** -- Handles all subcommands related to cosmetic pets.
_unlockflair [petFlairid]_ -- Unlocks a specific pet flair.

***

* **!teleport [zoneID] [Xcoord] [Ycoord] [Zcoord]** -- Teleports you to a specific location based on coordinates. (You can find a list of coordinates [here](https://github.com/NexusForever/NexusForever/wiki/List-of-Teleport-Locations).)

***

* **!title** -- Handles all subcommands related to cosmetic player titles.
* _!add [titleId]_ -- Add a specific title to a character based on title ID.
* _revoke [titleId]_ -- Revoke a specific title from a character based on title ID.
* _all_ -- Add all titles to a character.
* _none_ -- Remove all titles from a character.
