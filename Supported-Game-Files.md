This article contains info about the file types currently supported by Ryu Mod Manager.

## Supported archive/container files
All PAR archives. Any loose files that were originally inside a par will be loaded by the mod loader.

***

## Supported file types
ALL games files, except `.usm` movies for all games, and `.cpk`/`.hca`/`.adx` audio files in Yakuza 5 only.

Please refer to the [Current Limitations](https://github.com/SutandoTsukai181/YakuzaParless#current-limitations) section in the Parless readme for more info.

The current limitations mean that audio modding for Yakuza 5 still needs to be done manually, and pre-rendered cutscenes in all games have to be replaced inside the game's `/data/` directory. This may change in the future when support for these files is added.

**Note**: Yakuza: Like a Dragon has support for all files (`.usm` included), but currently has an issue where packed pars cannot be used. To avoid this issue, make sure your mod uses unpacked folders instead of pars (example: use `/mods/MyMod/chara/<some_files>` instead of `/mods/MyMod/chara.par`).