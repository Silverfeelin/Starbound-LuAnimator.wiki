By default, the LuAnimator uses the `dash` tech to apply and cycle through animations. If you have a conflicting tech mod, you have two options.

## Use a different tech
This will result in two techs having to be active on your character to use both mods. You can also use two different techs for the same slot, which allows you to 'switch' between the tech mods.

* Remove the tech script from the LuAnimator mod, located at `/LuAnimator/tech/dash/dash.lua`.
* Copy a different tech script from unpacked assets for the current version of the game.
* Place the copied tech script in the mod. Make sure the file name and directories match up with those of the game assets (eg. `\assets\tech\jump\multijump.lua` to `\LuAnimator\tech\jump\multijump.lua`).
* Open the new tech script in a text editor of your choice.
* Start a new line following the line `function init()`, and place the code below on this new line.
```lua
require "/scripts/luanimator.lua"
```
* Save the file.
* (Optional) Enable the new tech using `/enabletech <techname>` in singleplayer. Activate the tech through a tech console, obtainable by using the command `/spawnitem techconsole`.

## Combine both mods
This will result in both mods running through the same tech. The problem here is that uninstallation is more tedious than the other option, since you have to manually edit files to do so.

* Remove the tech script from the LuAnimator mod, located at `/LuAnimator/tech/dash/dash.lua`.
* Locate and open the tech script of the other tech mod (eg. `/MyTechMod/tech/dash/dash.lua`).
* Start a new line following the line `function init()`, and place the code below on this new line.
```lua
require "/scripts/luanimator.lua"
```
* Save the file.

**To uninstall the LuAnimator, you need to revert this change, or the other tech mod will crash on a missing script file!**