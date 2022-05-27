Each mod has a path_redirects property, which contains a hash with vanilla file paths as keys and modded file paths as values, when the game loads graphics, if the file is trying to load is defined in path_redirects of any loaded mods, it will load that instead, preferring to load from the mod that was loaded last if multiple are available. By default, this points to all newly defined pokemon in that mod, as well as new items. 
It is possible to overwrite vanilla graphics, in two ways.
* In the pokemon.txt file, you can set the "ModdedGraphics" key to 1 or true, which will force the game to load the graphics from the mod folder, even if those graphics are present in the vanilla game.
* In script, add any path that you wish to overwrite to your mod's path_redirects, like so:

`my_mod = $Modlist.index{|mod| mod.name == "MyModName"}` 

`my_mod.path_redirects[old_path] = new_path`