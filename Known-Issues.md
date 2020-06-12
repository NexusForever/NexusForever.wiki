This is a list of known issues, along with their temporary workarounds. Please note that specific known issues may vary from server to server, because not all private servers are guaranteed to be running off the same version of the project.

***

| Known Issue Description  | Possible Workaround |
| ------------- | ------------- |
| **General:** MANY prominent features available on live have not yet been implemented, such as combat, crafting, expeditions, dungeons, etc. Development is an ongoing process, but all the features of the live game WILL eventually be available.   | Check the project status [here](https://github.com/NexusForever/NexusForever/wiki/Project-Status).  |
| **General:** The action bar occasionally disappears.  | Equip a weapon and it should return!  |
| **General:** Commands like !boost and unlocks sometimes don't persist between logins.  | This is likely related to the save data in your APPDATA folder. Please be careful when doing so - but the fix is to remove the .ini and .xml files here. If the issue persists, also clear out AddonSaveData (but back up your KBT!)  |
| **Character Creation:** The Veteran status option during character creation is not functioning correctly yet.  | Always choose the Novice status.  |
| **Character:** Costumes, mounts or holo-wardrobe unlocks sometimes don't save.  | Try exiting the game rather than switching characters. It saves better than just logging out at the moment. You can also use alt+f4 to close the game.   |
| **Graphical:** When entering a populated area, other player characters will sometimes appear clumped around the teleport location.  | Ask the players already present to jump or move around. This will make them appear in their actual current positions.  |
| **Holo-Wardrobe:** The first outfit slot in the holo-wardrobe will only be saved once and does not update properly.  | Avoid using outfit slot one, or equip an outfit/dye combination you won't need to modify.  |
| **Holo-wardrobe:** Some outfit appearances, especially ones that were unavailable on live, are buggy and can cause issues in the holo-wardrobe.  | Take caution when adding and equipping new items, particularly ones unavailable on live.  |
| **Holo-wardrobe:** Helmets/hats equipped as costumes occasionally don't show up.  | Make sure you have a helmet equipped! Items equipped as costume pieces don't like to show if you don't have gear equipped in the corresponding slot.  |
| **Housing:** Porting from one player's skyplot to another will sometimes crash the client.  | Porting to a world location or back to your own plot first seems to reduce the chance of this happening.  |
| **Housing:** The rename function on skyplots is not updating correctly.  | After renaming your skyplot, you will have to zone away and return in order to see the updated name.  |
| **Housing:** The Neighbor/Roommate feature is currently not functional.  | Multiple people can log onto a single character simultaneously in order to co-decorate. NOTE: Only share your account credentials with people you trust!  |
| **Housing:** You will occasionally get a 'residence for that character doesn't exist' error.  | Enter the command **!house teleport [Character Name]** once to fix this issue.  |
| **Housing:** Deleting decor doesn't update in the crate.  | It IS functioning but won't update until you've relogged.   |
| **Housing:** Typing '/house decoradd [ID]' instead of '!house decoradd [ID]' will sometimes cause the command to stop working, making it impossible to crate new decor.  | A /reloadui usually fixes this.  |
| **Housing:** When placing decor not already in your crate, the decor will jump to a different location.  | Add the item to your crate, then place it. (When placing from the housing vendor, you can place, crate, then place again to avoid the issue.)  |
| **Housing:** After a server restart, placed decor will sometimes shift to a different position on a skyplot.  | Unlink/link the the affected decor items. They should pop it back to where they were before the restart. If a displaced decor item lingers, it was likely a phantom decor that was placed but didn't show until after a reset.   |
| **Mounts:** If you teleport while mounted on a hoverboard, the hoverboard will sometimes "stick" to your character's feet while running.  | Summon the hoverboard again, then unsummon it.  |
| **Classes:** The Abilities and AMP features are implemented, but currently unstable.  | Avoid tinkering with these systems.  |
| **NPCS:** Many NPCs across the world are not fully functional yet.  | N/A  |
| **Quests:** You can sporadically accept quests, but they are mostly non-functional at this time.   | If you have an active quest, open and then close your datachron to dispel the call notification.  |
| **Store:** The in-game store is visible and can be browsed, but purchase functionality is not yet available.  | All items in the store can be acquired through the **!item add [ID]** command if you happen to know the ID.  |
| **Social:** The Account Friend option is currently not functional.  | You can send and accept character friend requests.  |
| **Social:** User channels are not currently functional.  | You can join and use the /nexus chat channel (be sure to turn it on in your chat options). You can also create Circles to use as chat channels.  |
| **Social:** The Nexus channel (/n) will reset each time you teleport and turn on even in chat tabs where you previously had it turned off.  | Configure your chat tabs as desired, then /reloadui and alt+f4 out once to ensure settings were saved.   |





