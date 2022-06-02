This article explains how to manager the mod load order for your installed mods.

# Method A: Vortex
Follow this method if you installed your mods using Vortex.

## Load order
Vortex does not have a defined mod load order. Instead, it has a **Conflicts** menu where you can define rules to resolve conflicts. This way, it's much easier to install mods because you don't have to care about load order if the mods are compatible with each other (i.e. if they don't have any conflicts).

## Resolving conflicts
In the case there is a conflict, Vortex will notify you about it, and you will have to open the **Conflicts** menu and choose the priority of the conflicting mods. Simply set one mod to be "before" or "after" the other one, and the conflict will be resolved. Keep in mind that when conflicts happen, there's a big chance that the mods will not fully work as intended. 

***

# Method B: Manual Installation
Follow this method if you installed your mods manually.

## General load order
As explained in the [[Installing Mods|Installing Mods#Managing the mod load order]] article, the last mod in `ModLoadOrder.txt` has the highest priority, and will override files from other mods whenever there are conflicts.

***

## Disabling a mod
To disable a mod, you can either remove its line from the `ModLoadOrder.txt` file, or simply comment out its name. To comment out a line, add a semi-colon (`;`) before its name.

**Example:** Only `ExampleMod1` will be loaded, because `ExampleMod2` is commented out.
```
ExampleMod1
;ExampleMod2
```

After disabling a mod and saving the new `ModLoadOrder.txt` file, run `RyuModManagerCLI.exe` again to apply the changes.