This article explains how to manager the mod load order for your installed mods.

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