### During route network debugging, i've seen several target point entries in the AD_Debug folder. What do these mean?
- 1_ = end of a one-way route without connection  
- 2_ = angle for driving backwards is greater than 90°  
- 3_ = start of a one-way route without connection  
- 4_ = start or end of a two-way line without connection  
- 9_ = there could be a problem  

These disappear automatically when you disable route network debugging.

### Which line color means what?
- green = one-way route (main road)
- yellow = one-way route (secondary road)
- dark blue = passable in both directions (main road)
- brown = passable in both directions (secondary road)
- light blue = can be reversed 
 
### Is AD multiplayer compatible?
You can use AD in SP, hosted MP and on a server. There are only 2 things that do not work on a server: the route manager and the automatic creation of a route network if there is none in the savegame.
 
### AutoDrive does not start / is not displayed in the modlist
Delete all ZIP files with the name "AutoDrive" from your mods folder.  
Then download the file again from here: https://github.com/Stephan-S/FS25_AutoDrive/releases/latest/download/FS25_AutoDrive.zip  
Ensure that the file is saved with its original name and does not end with (1) or similar.  
It is also important that the FS is updated to the latest version.    

### The waypoints are no longer displayed in edit mode but the lines are
Press the right CTRL key.  

### Neither waypoints nor lines are displayed
Close the game and navigate to the folder "Documents\My Games\FarmingSimulator2025\shader_cache". Delete all files contained there.  
If you now load a savegame, the AD network should be visible again.  
Note: the cache will be rebuilt and the game may stutter during this time.  

### How can I load fertilizer and seeds?
The keyword is “multiselect” -> https://github.com/Stephan-S/FS25_AutoDrive/wiki/Info:-key-combinations#fruit-multiselect  
The reason for this is that you can decide for yourself whether, for example, fertilizer should also be filled into a seed drill for a job or not.