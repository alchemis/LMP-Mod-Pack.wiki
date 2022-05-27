This is a normal .ini file, and follows its syntax, with a few caveats.
* Lines that start with "[" are headers, and must also end with "]"
* Lines that start with "#" are considered comments and ignored, with the caveat that you cannot start a comment in the middle of a line.
* Comma separated values are loaded as an array (even if its just one comma!)
* Values that are numbers are loaded as ints.

It has two headers, they are as follows:

## [settings]
The required keys from here are:
* ModName: must be set to the same name as the parent mod folder!
* ModDesc: A text description for your mod, don't use commas here!
* ModPBS: which PBS files your mod loads, this key can be empty if your mod consists solely of scripts or maps
* hasScripts: set to true if you want .rb files (other than before_load.rb) in your mod folder to be loaded, false otherwise
* defaultLoadOrder: a positive integer, this value when your mod will be loaded if using the default settings, 1 will try to load as early as possible, 2 after that, etc.

Every other key is optional, they are:
* Maps: a comma-separated list of maps that your mod uses, formated as MapXXX, these are then loaded from the Maps subfolder.
* forceOverwriteTMS: if this is set to true, the TM cache will be cleared before loading the file. This is in case you want to change every single TM in the game, and thus don't want to mess around with using !Pokemon to remove them from a specific TM every time. Also set defaultLoadOrder to 1 if you are using this.
* selectiveOverwrite: if this is set to true, ALL keys in pokemon.txt are considered optional except for InternalName, thus you can, for example, overwrite only the base stats of a pokemon without changing anything else (or having to put it in your file). Any pokemon that aren't already in the game (whether they are from other mods or vanilla) **will be ignored** if this is enabled.

## [custom_settings]
You can define any custom settings you want for your mod here, they can be modified by the user on the ModManager, and are simply defined as key=value.
Use this if you want users to be able to change things about your mod, such as which shiny set to use, etc.
You can access these in script by first finding your mod object in the global variable $Modlist (do something like `my_mod = $Modlist.index{|mod| mod.name == "MyModName"}`), then accessing the custom_settings property, for example: `if my_mod.custom_settings["custtom_setting1"] == "true"`