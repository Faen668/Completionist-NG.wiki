# Dev Kit: adding mods to Completionist

Any mod's items, books, places, quests and more can get their own page in Completionist. **You don't need to write any code.** An addon (also called a patch) is two plain text files.

<img src="https://raw.githubusercontent.com/wiki/Faen668/Completionist-NG/images/patch-page.jpg" alt="A patch page in the Completionist window" width="100%">
<sub>An addon's page: its own tabs, Main/Side/Radiant quests, and a filter drop-down.</sub>

> **[⬇ Download the Dev Kit (zip)](https://github.com/Faen668/Completionist-NG/raw/master/devkit/Completionist-Dev-Kit.zip)**: the full guide and a template to copy.

## Where to start

| If you want to… | Read |
|---|---|
| Make your first addon, step by step | **[Your First Addon](Addon-Quick-Start)** |
| Look up a setting | **[Addon Reference](Addon-Reference)**: the file layout, FormIDs, entry settings, conditions, the drop-down |
| Track a particular kind of thing, or quests | **[Addon Types and Quests](Addon-Types-and-Quests)** |
| Write the text, test it, fix problems | **[Addon Text and Testing](Addon-Text-and-Testing)** |
| Copy a ready-made example | **[Addon Template](Addon-Template)** |
| Keep the Cell Scanner out of storage rooms or containers | **[Cell Scanner Exclusions](Cell-Scanner-Exclusions)** |
| Translate Completionist itself | **[Translating Completionist](Translating-Completionist)** |
| Build the plugin | **[Building from Source](Building-from-Source)** |

## What an addon is

An addon is two files that have the same name:

| File | What it holds |
|---|---|
| `MyMod.ini` | **What** to track: the FormIDs, how they're grouped, how each one is completed. |
| `MyMod.txt` | **What the player reads**: page names, headings, item names, hint text. |

The .ini never holds the text the player sees. It holds a **key** instead, such as `cTranslate_PageName1`.
Completionist looks that key up in the .txt file and shows the text it finds there.
This way someone can translate your addon by changing only the .txt file.

Give your files a name that no other addon is likely to use, such as `AuthorName_ModName.ini`.

---

## Where the files go

| File | Folder |
|---|---|
| `.ini` | `Data\SKSE\Plugins\CompletionistData\Addons\` |
| `.txt` | `Data\SKSE\Plugins\CompletionistData\Translations\` |

- Completionist reads every `.ini` in the Addons folder, and in any folder inside it.
- The .txt must have the same name as the .ini (`MyMod.ini` → `MyMod.txt`).
  To use a different name, or to share one .txt between several .ini files, see `OverrideLocalisationFileName` in [The Completionist Patch Data section](Addon-Reference#the-completionist-patch-data-section).
- Addons are read when the game starts. After you change a file, restart the game.

---

## How it fits together

```
[Completionist Patch Data]                 the page
   MCMPageName = cTranslate_MCMName      → "Bloodchill Armoury"  (in the sidebar)
   PageName1   = cTranslate_PageName1    → "Gear"                (tab 1)
   PageName2   = cTranslate_PageName2    → "Quests"              (tab 2)

[Weapons]     Type = 0, DisplayOnPage = 1  → a "Weapons" list on Gear
[Books]       Type = 1, DisplayOnPage = 1  → a "Books" list on Gear
[Quest list]  Type = 5, DisplayOnPage = 2  → the quests go on Quests
[Quest - The Frozen Vault]                 → one quest
```

Every `cTranslate_…` key is looked up in the .txt file, which holds the words the player reads.

## What you can track

| Type | What | Done when |
|---|---|---|
| `0` | Items | picked up |
| `1` | Books, notes, spell tomes | read (or picked up, if the player chooses) |
| `2` | Locations (map markers) | discovered |
| `3` | Enchantments | learnt by disenchanting |
| `4` | Shouts | every word learnt |
| `5` | Quests | completed, at a stage, or done a number of times |
| `6` | Fish | caught (or picked up) |
| `7` | Player homes | a quest stage, or the key |
| `8` | Pets | talked to, or a quest stage |
| `9` | Objects in the world (shrines, levers, fishing spots) | activated |

Full details: [Addon Types and Quests](Addon-Types-and-Quests).

## The Dev Kit files

**[⬇ Download the Dev Kit (zip)](https://github.com/Faen668/Completionist-NG/raw/master/devkit/Completionist-Dev-Kit.zip)**, or browse it [on GitHub](https://github.com/Faen668/Completionist-NG/tree/master/devkit). It holds:

| File | What it is |
|---|---|
| `Completionist Addon Guide.md` | Everything on these wiki pages, in one file. |
| `CompletionistAddon_Template.ini` | Every setting, with an example of each Type. Also on [Addon Template](Addon-Template). |
| `CompletionistAddon_Template.txt` | The translation file that goes with it. |
