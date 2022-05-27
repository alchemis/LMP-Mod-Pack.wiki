To make a map for your mod:
1.  Make a copy of pokemon reborn for your modded maps
2.  Open it in RPG Maker XP
3.  Make the map/edit the map that you want then save
4.  Go to the Data folder in your Reborn install and copy the map that you made/edited plus MapInfos.rxdata into your mod /Maps folder
5.  Make sure you have that map defined in mod_settings.ini
6.  Done!

A better way to make maps/events is coming soon™!

Note: if your map is an edit of a vanilla (or modded) one, only the tiles/events that are different from the base map will be loaded, this means that different mods that edit the same map are compatible by default, unless they edit the same event or the same tile, in which case the one loaded last will be the one in the game.

Known limitations:
* Map connections are not implemented yet.
* Switches/Variables can be accessed by every mod, so you'd have to prearrange with other modders to reserve a section for your own use, a better way to do this will be implemented soon.