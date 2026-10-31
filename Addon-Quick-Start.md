# Your First Addon

This walks you through a small addon from start to finish: a page with a list of weapons and one quest. It takes about fifteen minutes.

You'll need **xEdit** (SSEEdit) to look up FormIDs, and a text editor that can show tabs (Notepad++, VS Code, …).

> **In a hurry?** The [xEdit script](#the-quickest-start-the-xedit-script) at the bottom of this page writes a first draft for you.

---

## Step 1: Make the two files

Copy `CompletionistAddon_Template.ini` and `CompletionistAddon_Template.txt` from the [Dev Kit zip](https://github.com/Faen668/Completionist-NG/raw/master/devkit/Completionist-Dev-Kit.zip) (or from [Addon Template](Addon-Template)) and give them the **same new name**, one no other addon will use:

```
Faen_Bloodchill.ini
Faen_Bloodchill.txt
```

## Step 2: Describe the page

Open the .ini. Delete everything except `[Completionist Patch Data]`, and set it up:

```ini
[Completionist Patch Data]
Enabled = true
PluginFileName = Bloodchill.esp
MCMPageName = cTranslate_MCMName
PageName1 = cTranslate_PageName1
PageName2 = cTranslate_PageName2
```

- `PluginFileName` is your mod's plugin, **with** its extension. If it isn't in the player's load order, the whole addon is skipped.
- `MCMPageName` is the page's name in the sidebar. `PageName1` and `PageName2` are its tabs.
- These are **keys**, not text. The text goes in the .txt file (step 5).

## Step 3: Add a list of items

Find your weapons in xEdit. Write each FormID **without the load order**: `FE000801` in a light plugin becomes `0x000801`; `0A01ABCD` in a normal plugin becomes `0x01ABCD`.

```ini
[Weapons]
Enabled = true
Type = 0
DisplayOnPage = 1
SectionHeader_L = cTranslate_Header_Weapons
FormIDs = <<<LIST
0x000801, ; Frostbite Spear
0x000805, ; Bloodchill Bow
LIST
0x000805_Highlight = cTranslate_Hint_BloodchillBow
```

- `Type = 0` means items. `DisplayOnPage = 1` puts the list on the first tab.
- **End every FormID with a comma**, even the last one. A note may follow the comma.
- `0x000805_Highlight` adds a hint under the bow, telling the player where to find it.

Not sure which part is the load order? See [Write the FormID without the load order](Addon-Reference#write-the-formid-without-the-load-order).

## Step 4: Add a quest

Quests need a **Type 5** section on the tab where they'll show, then **one section per quest**:

```ini
[Quest list]
Enabled = true
Type = 5
DisplayOnPage = 2
SectionHeader_L = cTranslate_Header_Quests

[Quest - The Frozen Vault]
Enabled = true
DisplayOnPage = 2
UUID = Faen_Bloodchill_Quest01
EditorID = BloodchillVaultQuest
QuestName = cTranslate_QuestName01
HighlightText = cTranslate_QuestText01
QuestType = 0
CompletionType = 0
```

- `EditorID` is the quest's Editor ID from xEdit.
- `UUID` is a name for this quest that no other addon uses. Saves remember completed quests by it, so **never change it** once you've released the addon.
- `QuestType = 0` is a main quest (`1` side, `2` radiant). `CompletionType = 0` counts it when the game marks it done.

More ways to complete a quest: [Quests](Addon-Types-and-Quests#quests).

## Step 5: Write the text

Open the .txt. Each line is **the key, a TAB, a `|`, then the text**:

```
- Bloodchill Armoury, for Completionist
cTranslate_MCMName	|Bloodchill Armoury
cTranslate_PageName1	|Gear
cTranslate_PageName2	|Quests
cTranslate_Header_Weapons	|Weapons
cTranslate_Hint_BloodchillBow	|On the altar in Frostmoon Crag.
cTranslate_Header_Quests	|Quests
cTranslate_QuestName01	|The Frozen Vault
cTranslate_QuestText01	|Quest giver: Hrolf, in Winterhold. Needs level 10.
```

> **Watch out:** the gap after the key must be a **TAB**, not spaces. Many editors turn tabs into spaces, so check that setting. Start the file with a `-` note line, as above.

## Step 6: Install and test

1. Put the files in place:

   | File | Folder |
   |---|---|
   | `Faen_Bloodchill.ini` | `Data\SKSE\Plugins\CompletionistData\Addons\` |
   | `Faen_Bloodchill.txt` | `Data\SKSE\Plugins\CompletionistData\Translations\` |

2. Add `Log = true` to `[Completionist Patch Data]` while you test.
3. Start the game (addons are only read at start-up) and load a save.
4. Open Completionist. Your page is under **Patches** in the sidebar.
5. Open `Documents\My Games\Skyrim Special Edition\SKSE\Completionist.log`: it lists each entry, and why any was skipped.
6. Set `Log = false` again before you release it.

Text showing as `cTranslate_…`? That key is missing from the .txt, spelled differently, or the line has spaces instead of a TAB. More fixes: [Common mistakes](Addon-Text-and-Testing#common-mistakes).

## Done!

That's a working addon. From here you can:

- add books, locations, shouts, fish, homes, pets and more ([Addon Types and Quests](Addon-Types-and-Quests));
- count several versions of an item as one ([Variations](Addon-Reference#variations));
- show or hide things depending on other mods ([Install conditions](Addon-Reference#install-conditions));
- add a drop-down for questlines the player has to choose between ([The filter drop-down](Addon-Reference#the-filter-drop-down)).

---

## The quickest start: the xEdit script

Completionist Addons comes with an xEdit script, `Completionist_Output_Patch.pas`, that writes a first draft for you.

1. Put the script in xEdit's `Edit Scripts` folder.
2. In xEdit, select the records you want to track (or a whole plugin).
3. Right-click → **Apply Script** → `Completionist_Output_Patch`.
4. It writes `<PluginName>.ini` and `<PluginName>.txt` to `Completionist Patches\` in xEdit's folder.

The script sorts records into weapons, armour, books, keys, map markers, quests and so on.
Then go through the draft:

- Remove anything that shouldn't be tracked.
- Fill in the quest hint text. The script writes `Empty` for every quest.
- Check each quest's `QuestType` and `CompletionType`. The script sets every quest to a side quest that completes the normal way.
- Add display names, hints and variations where they help ([Settings for one entry](Addon-Reference#settings-for-one-entry)).


---

<table width="100%"><tr><td align="left">← [Dev Kit](Dev-Kit)</td><td align="right">[Addon Reference](Addon-Reference) →</td></tr></table>
