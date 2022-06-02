This article explains how to uninstall a mod. Follow the same method you used for installing mods.

# Method A: Vortex
Follow this method if you installed your mods using Vortex.

## A.1) Uninstall the mod from Vortex
Simply right click on the mod you want to remove in Vortex and click Uninstall. Vortex should take care of everything.

***

# Method B: Manual Installation
Follow this method if you installed your mods manually.

## B.1) Remove the mod from ModLoadOrder.txt
This step should be done whenever a mod is uninstalled. Just remove the line with the mod's name.

## B.2) Delete the mod
Open the `\mods\` folder inside your game's directory and delete the folder of the mod you want to uninstall.

## B.3) Applying the new load order (IMPORTANT)
After uninstalling a mod, some other mods can have files that were overridden by files in the uninstalled mod. These files will not be loaded until the new load order is applied. To do this, simply run `RyuModManagerCLI.exe` again and wait for the changes to be applied.