# This page is no longer updated! See the latest command documentation [here](https://www.emulator.ws/documentation/command-documentation)!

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

* **!achievement** -- Locked command, only available to higher tier member roles.    

***

* **!broadcast** -- Locked command, only available to higher tier member roles.  

***

* **!character** -- Brings up a list of commands available for character progression.    
* _addxp [amount]_ -- Adds the specified amount of experience points to your character. 
* _level [value]_ -- Boosts your character to the specified level. 

***

* **!currency** -- Brings up a list of commands that allow you to grant yourself various in-game currencies.   
* _add [Currency ID] [amount]_ -- Adds a specified amount of the indicated currency to your character.
* _list_ -- Lists available types of currency along with their IDs.

***

* **!disable** -- Locked command, only available to higher tier member roles.      

***

* **!door** -- A command that allows you to manipulate in-world doors.   
* _open_ -- Opens all doors within a 10m range.
* _close_ -- Closes all doors within a 10m range.

***

* **!entitlement** -- Brings up a list of commands that allows you to grant account and character entitlements.  
* _account [Entitlement ID] [amount]_ -- Grants the specified amount of a particular account entitlement.
* _character [Entitlement ID] [amount]_ -- Grants the specified amount of a particular character entitlement.
* _list_ -- Lists all entitlements currently applied to your account and character.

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
* _find [Item Name]_ -- Search for an item by name or keyword.

> TIP: The [Galaxy Library](https://www.curseforge.com/wildstar/ws-addons/galaxy-library) addon is a helpful way to look up item IDs while in-game. The jabbithole website is also a good online source. 

***

**!loc** or **!location** -- Returns your current coordinates. Useful for bug reports. 

***

* **!movement** -- Brings up a series of commands that modify NPC movement.    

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

* **!quest** -- Brings up a list of commands that allow you to manipulate in-game quests.    
* _add [Quest ID]_ -- Grants the specified quest to your character.
* _achieve [Quest ID]_ -- Completes all objectives for the specified quest.
* _achieveobjective [Quest ID] [Objective ID]_ -- Completes a single objective for the specified quest. 

***

* **!realm** -- Locked command, only available to higher tier member roles.      

***

* **!save** -- Locked command, only available to higher tier member roles.    

***

* **!spell** -- Brings up a list of commands to manipulate spells.    

***

* **!teleport [zoneID] [Xcoord] [Ycoord] [Zcoord]** -- Teleports you to a specific location based on coordinates. (You can find a list of coordinates [here](https://github.com/NexusForever/NexusForever/wiki/List-of-Teleport-Locations).)

***

* **!title** -- Handles all subcommands related to cosmetic player titles.
* _!add [titleId]_ -- Add a specific title to a character based on title ID.
* _revoke [titleId]_ -- Revoke a specific title from a character based on title ID.
* _all_ -- Add all titles to a character.
* _none_ -- Remove all titles from a character.
