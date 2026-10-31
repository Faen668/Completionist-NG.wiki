# Addon Reference

Every setting in an addon's .ini file. New to addons? Start with [Your First Addon](Addon-Quick-Start).

**On this page:** [How the .ini file works](#how-the-ini-file-works) · [Completionist Patch Data](#the-completionist-patch-data-section) · [Pages and tabs](#pages-sections-and-the-completionist-window) · [Section settings](#section-settings) · [FormIDs](#formids-what-to-write-in-the-list) · [Settings for one entry](#settings-for-one-entry) · [Variations](#variations) · [Install conditions](#install-conditions) · [The filter drop-down](#the-filter-drop-down)

**Other pages:** [Addon Types and Quests](Addon-Types-and-Quests) · [Addon Text and Testing](Addon-Text-and-Testing)

---

## How the .ini file works

An .ini file is made of **sections** and **settings**.

```ini
[Section Name]
Setting = value
```

A few rules to know:

- **Comments go on their own line** and start with `;`.
  Don't put a comment after a value: `Type = 0 ; items` makes the value `0 ; items`.
  The only place a comment may follow a value is inside a FormIDs list ([FormIDs: what to write in the list](Addon-Reference#formids-what-to-write-in-the-list)).
- **Setting names don't care about upper or lower case.** `EditorID` and `EditorId` are the same.
- **Every section needs its own name.** Two sections with the same name are merged into one.
- **Every section needs `Enabled = true`**, or it is skipped. This includes the top section and each quest.
- **True or false** can be written `true`/`false`, `yes`/`no`, `on`/`off` or `1`/`0`.
- Spaces around `=` don't matter.

---

## The `[Completionist Patch Data]` section

This section comes first. It describes the whole addon.

| Setting | Needed? | What it does |
|---|---|---|
| `Enabled` | **Yes** | `true` to load the addon. Leaving it out counts as `false`. |
| `PluginFileName` | **Yes** | The plugin most of your FormIDs come from, with its extension, e.g. `MyMod.esp`. If this plugin isn't in the load order, the whole addon is skipped. |
| `MCMPageName` | **Yes** | Translation key for the page's name in the Completionist window's list of pages. |
| `PageName1`, `PageName2`, … | **Yes** (at least `PageName1`) | Translation keys for the tabs on your page. Number them 1, 2, 3 with no gaps: Completionist stops counting at the first missing number. See [Pages, sections and the Completionist window](Addon-Reference#pages-sections-and-the-completionist-window). |
| `PageName1_InstallCondition`, … | No | Only show that tab when a condition is met. See [Install conditions](Addon-Reference#install-conditions). |
| `InstallCondition` | No | Only load the addon when a condition is met. See [Install conditions](Addon-Reference#install-conditions). |
| `Priority` | No | Where your page sits in the list. Lower numbers come first. Pages with the same priority are sorted by name. Default `0`. |
| `Header` | No | Translation key for a heading in the list of pages. Addons with the same heading text are listed together under it. Without a header, your page goes under "Mod Added Patches" (or "Vanilla Tracking", see the next row). |
| `IsVanillaTracking` | No | `true` only for addons that track the base game or Creation Club content. Those pages are listed first, in the Collections group. Leave it `false` for mods. |
| `SortMode` | No | How entries are ordered in each section. `0` = A to Z (default). `1` = A to Z, ignoring a leading "The", "A" or "An". `2` = the order you wrote them in the FormIDs list. |
| `OverrideLocalisationFileName` | No | The name of the translation file to use instead of `<ini name>.txt`, e.g. `MyMods_Shared.txt`. Several .ini files can share one .txt this way, as long as all their keys are different. |
| `Log` | No | `true` writes what happened to each entry to Completionist's log. Use it while you make the addon, and set it back to `false` before you release it. See [Testing your addon](Addon-Text-and-Testing#testing-your-addon). |
| `DropDownMenu`, `DropDownMenu_Name`, `DropDownMenu_Highlight`, `DropDownMenu_Option_1`, … | No | A drop-down that filters the page. See [The filter drop-down](Addon-Reference#the-filter-drop-down). |

---

## Pages, sections and the Completionist window

Each addon .ini gets **one page** in the Completionist window.

- `MCMPageName` is the page's name in the list on the left.
- `PageName1`, `PageName2`, … are the **tabs** across the top of the page. With only one tab, the page shows no tab bar.
- Every other `[section]` in the .ini is a **list with a heading** on one of those tabs. `DisplayOnPage` says which tab.

```
MCMPageName  →  "Bloodchill Armoury"        (the page)
PageName1    →  "Gear"                      (tab 1)
   [Weapons]     DisplayOnPage = 1  →  "Weapons" list on tab 1
   [Armour]      DisplayOnPage = 1  →  "Armour" list on tab 1
PageName2    →  "Quests"                    (tab 2)
   [Quest list]  DisplayOnPage = 2, Type = 5 →  the quests on tab 2
```

- A list with nothing in it (its plugin is missing, or none of its FormIDs were found) is removed.
  A tab with no lists left is removed too, and the other tabs move up.
- There is no limit on how many entries a list or a tab can hold.
- Quests are shown the same way as Completionist's own quest pages: Main, Side, Radiant and Completed.

---

## Section settings

Use these in every section except quest sections (quests are in [Quests](Addon-Types-and-Quests#quests)).

| Setting | Needed? | What it does |
|---|---|---|
| `Enabled` | **Yes** | `true` to load this section. |
| `Type` | **Yes** | What kind of thing the list holds, from `0` to `9`. See [The Types, one by one](Addon-Types-and-Quests#the-types-one-by-one). One section holds one Type. |
| `DisplayOnPage` | **Yes** | Which tab the list goes on: `1` for `PageName1`, `2` for `PageName2`, and so on. It must be a tab you named. |
| `SectionHeader_L` | **Yes** | Translation key for the list's heading. |
| `SectionHeader_R` | No | Translation key for the right-hand heading in older versions of Completionist ("Found", "Read"). The current window doesn't show it. |
| `FormIDs` | **Yes** (not for Type 5) | The things to track. See [FormIDs: what to write in the list](Addon-Reference#formids-what-to-write-in-the-list). |
| `InstallFrom` | No | The plugin this section's FormIDs come from, if it isn't `PluginFileName`. |
| `InstallCondition` | No | Only load this section when a condition is met. See [Install conditions](Addon-Reference#install-conditions). |

---

## FormIDs: what to write in the list

### Write the FormID without the load order

In xEdit a FormID looks like `FE000807` or `0A01ABCD`.
The first part is the plugin's place in **your** load order. It's different for every player, so leave it out.
Write `0x` and then the rest:

| Plugin kind | In xEdit | Write |
|---|---|---|
| Normal .esp / .esm | `0A01ABCD` (first 2 digits are the load order) | `0x01ABCD` |
| Light plugin (.esl, or ESL-flagged) | `FE000807` (first 5 digits are the load order) | `0x000807` |

Leading zeros don't matter to Completionist: `0x807` and `0x000807` find the same record.
But write each FormID the **same way everywhere** in the file, because the entry settings in [Settings for one entry](Addon-Reference#settings-for-one-entry) use it as a name.

Not sure which part is the load order? Select the record in xEdit and read the bar at the top, e.g. `[FE 000]`.
Mod Organizer 2 also shows it in the Plugins tab, to the right of each plugin.

### Writing the list

You can write the list on one line:

```ini
FormIDs = 0x000801,0x000802,0x000803,
```

Or as a list, one per line, with a name after each one so you can find it later:

```ini
FormIDs = <<<LIST
0x000801, ; Iron Spear
0x000802, ; Steel Spear
0x000803, ; Elven Spear
LIST
```

How the list works:

- `<<<LIST` starts the list and a line with just `LIST` ends it.
  You can use another word instead of `LIST` (`<<<WEAP` … `WEAP`), as long as both match.
- **End every FormID with a comma**, including the last one.
- After the comma you can add `; a note`. Completionist ignores it.
  Keep `0x` out of these notes, because Completionist treats any `0x` it finds as a FormID.

### FormIDs from another plugin: `0xID*Plugin.esp`

If a FormID comes from a different plugin than `PluginFileName` (or `InstallFrom`), add `*` and that plugin's name:

```ini
FormIDs = <<<LIST
0x01579F*HearthFires.esm, ; Lakeview Manor Charter
0x0157A0*HearthFires.esm, ; Windstad Manor Charter
0x000D63*ccbgssse036-petbwolf.esl, ; Bone Wolf
LIST
```

Each FormID without a `*` comes from the section's `InstallFrom`, or from `PluginFileName` if the section has none.
If that plugin isn't in the load order, the entry is skipped and the rest of the list still loads.

### Only load an entry when another mod is or isn't installed

Add one condition to the end of the FormID:

| Write | Meaning |
|---|---|
| `0x000800<!OtherMod.esp,` | Load this entry only if `OtherMod.esp` is **not** installed. |
| `0x000800<&OtherMod.esp,` | Load this entry only if `OtherMod.esp` **is** installed. |
| `0x000800*Patch.esp<&OtherMod.esp,` | Load it from `Patch.esp`, only if `OtherMod.esp` is installed. |

One condition fits here. For more than one, use `0x000800_InstallCondition` (see [Settings for one entry](Addon-Reference#settings-for-one-entry) and [Install conditions](Addon-Reference#install-conditions)).

Example: the mod Undeath has a spell tome `0x05839E`, but "Undeath Classical Lichdom" removes it.
`0x05839E<!Undeath_ClassicalLichdom.esp,` tracks the tome only when that add-on isn't installed.

---

## Settings for one entry

These settings belong to one FormID in a section. Put them in the same section as the FormID, after the list.
Each one starts with the FormID **written exactly as in the list**, then `_` and the setting.

| Setting | Works with Types | What it does |
|---|---|---|
| `0x000800 = …` | 0, 1, 6, 9 | **Variations**: other FormIDs that count as this entry. See below. |
| `0x000800_DisplayName` | all | Translation key for the name to show instead of the record's own name. Only changes what Completionist shows. |
| `0x000800_Highlight` | all | Translation key for a hint shown under the entry, e.g. where to find it. |
| `0x000800_Visibility` | all | Which drop-down option shows this entry: `1` for `DropDownMenu_Option_1`, `2` for option 2, and so on. See [The filter drop-down](Addon-Reference#the-filter-drop-down). |
| `0x000800_InstallCondition` | all | Only load this entry when a condition is met. See [Install conditions](Addon-Reference#install-conditions). |
| `0x000800_PickupEnabled` | 6 (Fish) | `true`: picking the fish up also completes it, not only catching it. Default `false`. |
| `0x000800_Type` | 7, 8 | How the home or pet is completed. See [The Types, one by one](Addon-Types-and-Quests#the-types-one-by-one). |
| `0x000800_Stage` | 7, 8 | The quest stage that completes the home or pet. |
| `0x000800_OptionalStage` | 7 | Read, but not used yet. Set it to `0`. |

If the entry has a plugin, the setting may use the whole entry as its name:
`0x000800*OtherMod.esp_DisplayName = …`. Completionist looks for that first, then for `0x000800_DisplayName`.
You need the long form only when one list has the same FormID from two plugins.
`_PickupEnabled`, `_Type`, `_Stage` and `_OptionalStage` only work in the short form.

### Variations

Some items come in several versions: levelled copies, enchanted copies, a 1-handed and a 2-handed version.
The Amulet of Articulation has seven. Collect one at level 10, find a different one at level 40, and it would look like a new item.

To count every version as the same entry, list the main FormID in `FormIDs` and the others like this:

```ini
FormIDs = <<<LIST
0x09DFF7*Skyrim.esm, ; Amulet of Articulation
LIST
0x09DFF7*Skyrim.esm = 0x0F6904*Skyrim.esm,0x0F690D*Skyrim.esm,0x0F690E*Skyrim.esm,0x0F690F*Skyrim.esm,0x0F6910*Skyrim.esm,0x0F6911*Skyrim.esm,
```

- Only the main FormID goes in `FormIDs`.
- Write the variations on one line, separated by commas.
- Each variation can have its own `*Plugin.esp` and one `<!` or `<&` condition, like in [FormIDs: what to write in the list](Addon-Reference#formids-what-to-write-in-the-list).
- Finding any version completes the entry.

---

## Install conditions

An install condition loads something only when certain plugins are, or aren't, in the load order.
You can put one on the whole addon, a tab, a section, a quest or a single entry:

| Where | Setting |
|---|---|
| The whole addon | `InstallCondition` in `[Completionist Patch Data]` |
| One tab | `PageName2_InstallCondition` in `[Completionist Patch Data]` (every list on that tab is hidden) |
| One section or one quest | `InstallCondition` in that section |
| One entry | `0x000800_InstallCondition` in that entry's section |

How to write one:

- `<&Plugin.esp` means "this plugin **is** installed".
- `<!Plugin.esp` means "this plugin is **not** installed".
- Write several in a row to need **all** of them: `<&A.esp<!B.esp` = A is installed **and** B isn't.
- Separate groups with a comma to need **any one** of them: `<&A.esp,<&C.esp` = A **or** C is installed.

```ini
; Load if SomeMod1 is missing and SomeMod2 is there, OR if both SomeMod3 and SomeMod4 are there.
InstallCondition = <!SomeMod1.esp<&SomeMod2.esm,<&SomeMod3.esp<&SomeMod4.esm
```

---

## The filter drop-down

A drop-down at the top of your page lets the player pick which entries to show.
Use it for things like a mod with three questlines where the player can only follow one.

In `[Completionist Patch Data]`:

```ini
DropDownMenu = true
DropDownMenu_Name = cTranslate_Filter_Name
DropDownMenu_Highlight = cTranslate_Filter_Hint
DropDownMenu_Option_1 = cTranslate_Filter_Option1
DropDownMenu_Option_2 = cTranslate_Filter_Option2
DropDownMenu_Option_3 = cTranslate_Filter_Option3
```

- `DropDownMenu_Name` is its label and `DropDownMenu_Highlight` is the tooltip.
- Number the options 1, 2, 3 with no gaps.
- Tie an entry to an option with `0x000800_Visibility = 2`, or a quest with `Visibility = 2`. The numbers match the options: `2` is `DropDownMenu_Option_2`.
- An entry or quest **without** a Visibility setting always shows.
- One with a Visibility setting shows only while its option is picked.


---

<table width="100%"><tr><td align="left">← [Your First Addon](Addon-Quick-Start)</td><td align="right">[Addon Types and Quests](Addon-Types-and-Quests) →</td></tr></table>
