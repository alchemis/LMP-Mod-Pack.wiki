This involves minor script editing, check ExampleMod for an example on how it works.
Basically what you do is:
* Make a script in your mod that does the following:
* Inside a class (so your variables don't become global): make hashes with your forms, in the same format as MultipleForms.rb (and your mega stones, if needed)
* Merge those hashes with the vanilla ones by running these three lines (outside of your class):

`$MegaStones.merge!(ExampleModForms::ModMegaStones)`

`PBStuff.reloadMegastones`

`PokemonForms.merge!(ExampleModForms::ModForms)`



Known limitations: 
* Pokemon that have a default form defined will revert to that form after battle, even if they also have a regional form, this means that at the moment you cannot give a pokemon both regional forms and mega forms. The workaround is to make your regional variants into different species altogether. This may change in the future.
* Because of how the load order works, if several mods add forms to the same pokemon, only the latest loaded mod's forms will be present in the game. This may also change in the future.