# Cell Scanner Exclusions

The [Cell Scanner](Cell-Scanner) lists everything still to find around the player. Some places and containers shouldn't be scanned: a museum's display rooms, a mod's storage chests, a merchant's stock box. Exclusion files leave them out for every player who has your mod.

Players can also exclude cells and items themselves in game. These files are for mod authors and patch makers who want it done for everyone.

## Where the files go

| Leave out… | Put the .ini in |
|---|---|
| a whole **cell** (an interior) | `Data\SKSE\Plugins\CompletionistData\Exclusions\Cell Scanner Exclusions\Cells\` |
| a **reference**: a container, an actor, a placed item | `Data\SKSE\Plugins\CompletionistData\Exclusions\Cell Scanner Exclusions\References\` |

- Completionist reads every `.ini` in these folders (and folders inside them) when the game starts.
- Name the file after your mod, such as `MyMod.ini`, so it doesn't overwrite someone else's.

## Writing the file

Any section name works. Each section needs a `FormIDs` list, written like an addon's ([FormIDs](Addon-Reference#formids-what-to-write-in-the-list)), with the plugin after every FormID:

```ini
[Excluded Containers]
FormIDs = <<<Containers
	0x2F38F5*MyMod.esp, ; Storage chest, Bloodchill Manor
	0x2F38F8*MyMod.esp, ; Merchant stock chest
	0x0DBDB1*MyMod.esp, ; Display case
Containers
```

```ini
[Excluded Cells]
FormIDs = <<<Cells
	0x1252E1*MyMod.esp, ; Bloodchill Manor - Gallery
	0x18F66E*MyMod.esp, ; Bloodchill Manor - Vault
Cells
```

- Write the FormID **without the load order** (`0x` and then the rest), the same as in an addon.
- Always add `*YourPlugin.esp` after the FormID. If that plugin isn't in the load order, the line is skipped.
- End each one with a comma. A `; note` may follow the comma.
- Use the **cell's** FormID in the Cells folder, and the placed **reference's** FormID (not its base object) in the References folder.

## Checking it worked

`Completionist.log` (in `Documents\My Games\Skyrim Special Edition\SKSE\`) has a line for every FormID it excluded:

```
Excluded 0x2F38F5 from MyMod.esp
```

## Examples that come with Completionist

Completionist ships exclusions for Legacy of the Dragonborn's museum rooms and for storage in mods such as 3DNPC, Amulets of Skyrim, Fishing, Vigilant and Travelling Merchant Caravans. Look in the folders above for working examples.
