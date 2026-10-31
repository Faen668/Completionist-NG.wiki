# Installation

## What you need

| | |
|---|---|
| **Skyrim Special Edition or Anniversary Edition** | Check the [Nexus page](https://www.nexusmods.com/skyrimspecialedition/mods/46358) for the game versions supported. |
| **SKSE64** | [skse.silverlock.org](https://skse.silverlock.org/) |
| **Address Library for SKSE Plugins** | [Nexus Mods](https://www.nexusmods.com/skyrimspecialedition/mods/32444) |

### Optional, but worth having

| Mod | What it adds to Completionist |
|---|---|
| **SkyUI** | Icons next to tracked items in your inventory, containers, shops and gift menus, plus the **Completionist** sort. See [Item Icons and Crosshair Tags](Item-Icons-and-Crosshair-Tags). |
| **Legacy of the Dragonborn** | Museum mode: icons, tags and sorting for what can go in the museum and what's already on display. |
| **QuickLootIE** | The same Completionist icons in its loot window. |

## Installing

1. Install Completionist with your mod manager (Mod Organizer 2, Vortex, …).
2. Install any **patches** for the mods you use. Each patch gives that mod its own page in the window.
3. Start the game through **SKSE64**.
4. Load a save, or start a new game, and press **Home**.

The first time the window opens, it offers a short **guided tour**. It takes about a minute. See [Getting Started](Getting-Started).

## Where Completionist keeps its files

| What | Where |
|---|---|
| The plugin | `Data\SKSE\Plugins\Completionist.dll` |
| Data, translations, fonts, addons | `Data\SKSE\Plugins\CompletionistData\` |
| **Your settings** | `Documents\My Games\Skyrim Special Edition\SKSE\Completionist.ini` |
| **The log** | `Documents\My Games\Skyrim Special Edition\SKSE\Completionist.log` |
| Screenshots taken with Completionist | `Documents\My Games\Skyrim Special Edition\SKSE\Completionist\Screenshots\` |

Your settings live in **My Games**, not in the mod folder. Updating or reinstalling the mod doesn't reset them, and they're the same in every save.

What you've found is kept **in each save**, so each character has their own progress.

## Updating

Install the new version over the old one, the same way you installed it. Your settings and your saves' progress carry over.

> **Tip:** The game only loads SKSE plugins at start-up. After updating, restart the game, not just your save.

## Coming from the old Completionist (the MCM version)

The NG version replaces the MCM with its own window. There's nothing to set up in the MCM any more: everything is in **Settings** (the cog at the top of the window). Saves made with the older version load fine, and quests you completed before are picked up.

## Uninstalling

Remove the mod in your mod manager. Completionist has no Papyrus scripts, so it leaves nothing running in your save. As with any mod, keep a backup save first. Delete `Completionist.ini` in My Games too if you don't want to keep your settings.
