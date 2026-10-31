# Addon Types and Quests

What each `Type` tracks and how it's completed, then everything about quests.

**On this page:** [Items](#type-0-items) · [Books](#type-1-books) · [Locations](#type-2-locations) · [Enchantments](#type-3-enchantments) · [Shouts](#type-4-shouts) · [Quest list](#type-5-quests) · [Fish](#type-6-fish) · [Player Homes](#type-7-player-homes) · [Pets](#type-8-pets) · [Objects](#type-9-interactable-objects) · [Quests](#quests) · [Favour quests](#favour-quests)

---

## The Types, one by one

Each section has one `Type`. It decides what the FormIDs are and how an entry is completed.

The player can choose which Types Completionist tracks (`TrackedEntityTypes` in Completionist's settings file, `Documents\My Games\Skyrim Special Edition\SKSE\Completionist.ini`).
Sections of a Type the player turned off are skipped.

### Type 0: Items

- **List:** the item records themselves: weapons, armour, clothing, jewellery, ammo, potions, food, ingredients, keys, misc items, soul gems.
- **Completed when:** the item is added to the player's inventory.
- **Extras:** variations, `_DisplayName`, `_Highlight`, `_Visibility`.
- Items with no name are skipped, because they can't be picked up.
- Items Completionist already tracks itself are skipped, so you don't need to remove them.
  Their variations are added to Completionist's own entry.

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
0x000801 = 0x000802,0x000803,
0x000805_Highlight = cTranslate_Hint_BloodchillBow
```

### Type 1: Books

- **List:** book records: books, notes, journals, spell tomes, skill books.
- **Completed when:** the player reads the book. If the player turned on "count books when picked up", picking it up counts too.
- **Extras:** variations, `_DisplayName`, `_Highlight`, `_Visibility`.
- If the player set `RestrictBooksToTomesAndSkillBooks`, only spell tomes and skill books load.

```ini
[Books]
Enabled = true
Type = 1
DisplayOnPage = 1
SectionHeader_L = cTranslate_Header_Books
FormIDs = <<<LIST
0x000810, ; The Frozen Vault
0x000811, ; Spell Tome: Ice Lance
LIST
```

### Type 2: Locations

- **List:** the **map marker reference** in the world (a placed `REFR` whose base object is `MapMarker`, `00000010`). Use the reference's own FormID.
- **Completed when:** the marker is discovered, meaning it shows on the map and the player can fast travel to it.
- **Name:** the map marker's name.
- **Extras:** `_Highlight`, `_Visibility`. The player gets a button to put a quest marker on the place.
- Avoid `_DisplayName` here. Completionist matches the discovery message by the marker's name, so a different name means the place is only marked found the next time the map is opened.

```ini
[Locations]
Enabled = true
Type = 2
DisplayOnPage = 1
SectionHeader_L = cTranslate_Header_Locations
FormIDs = <<<LIST
0x000820, ; Bloodchill Manor
0x000821, ; Frostmoon Crag
LIST
```

### Type 3: Enchantments

- **List:** the playable base enchantment (called "Object Effect", `ENCH`, in xEdit).
- **Completed when:** the player learns it by disenchanting.
- **Extras:** `_DisplayName`, `_Highlight`, `_Visibility`.

```ini
[Enchantments]
Enabled = true
Type = 3
DisplayOnPage = 1
SectionHeader_L = cTranslate_Header_Enchantments
FormIDs = 0x000830,0x000831,
```

### Type 4: Shouts

- **List:** the shout record (`SHOU`).
- **Completed when:** the player has learned every word. Each word learned shows on the entry.
  One- and two-word shouts are complete once their words are learned.
- **Extras:** `_DisplayName`, `_Highlight`, `_Visibility`.

```ini
[Shouts]
Enabled = true
Type = 4
DisplayOnPage = 1
SectionHeader_L = cTranslate_Header_Shouts
FormIDs = 0x000840,
```

### Type 5: Quests

A Type 5 section has **no FormIDs**. It marks the tab where your quests appear.
The quests themselves are their own sections, explained in [Quests](Addon-Types-and-Quests#quests).

```ini
[Quest list]
Enabled = true
Type = 5
DisplayOnPage = 2
SectionHeader_L = cTranslate_Header_Quests
```

### Type 6: Fish

- **List:** the fish item that goes into the player's inventory.
- **Completed when:** the player catches it with the Fishing Creation.
  With `_PickupEnabled = true`, picking it up any other way counts too. Use that for fish that can't be caught, only found.
- **Extras:** variations, `_DisplayName`, `_Highlight`, `_Visibility`, `_PickupEnabled`.

```ini
[Fish]
Enabled = true
Type = 6
DisplayOnPage = 1
SectionHeader_L = cTranslate_Header_Fish
FormIDs = <<<LIST
0x000850, ; Frost Pike
0x000851, ; Glacier Crab
LIST
0x000850_Highlight = cTranslate_Hint_FrostPike
0x000851_PickupEnabled = true
```

### Type 7: Player Homes

Each home is completed one of two ways. Set it with `_Type`:

| `_Type` | List this | Completed when |
|---|---|---|
| `0` | the **quest** that hands over the house | the quest reaches the stage in `_Stage` |
| `1` | the house's **key** | the key is added to the player's inventory |

A quest's or key's name rarely reads well as a house name, so give each home a `_DisplayName`.

```ini
[Homes]
Enabled = true
Type = 7
DisplayOnPage = 1
SectionHeader_L = cTranslate_Header_Homes
FormIDs = <<<LIST
0x000860, ; quest: MyModBuyManorQuest
0x000861, ; key: Frostmoon Cabin Key
LIST
0x000860_Type = 0
0x000860_Stage = 200
0x000860_OptionalStage = 0
0x000860_DisplayName = cTranslate_Home_Manor
0x000861_Type = 1
0x000861_DisplayName = cTranslate_Home_Cabin
```

### Type 8: Pets

Each pet is completed one of two ways. Set it with `_Type`:

| `_Type` | List this | Completed when |
|---|---|---|
| `0` | the pet's **actor base** (`NPC_`) | the player activates (talks to) the pet |
| `1` | the **quest** that gives the pet | the quest reaches the stage in `_Stage` |

```ini
[Pets]
Enabled = true
Type = 8
DisplayOnPage = 1
SectionHeader_L = cTranslate_Header_Pets
FormIDs = <<<LIST
0x000870, ; Snow Fox (actor)
0x000871, ; quest: MyModAdoptWolfQuest
LIST
0x000870_Type = 0
0x000871_Type = 1
0x000871_Stage = 50
0x000871_DisplayName = cTranslate_Pet_Wolf
```

### Type 9: Interactable objects

- **List:** a **placed object in the world** (a `REFR`): a shrine, a lever, a fishing spot, a statue. Use the reference's own FormID, not its base object's.
- **Completed when:** the player activates it.
- **Name:** the object's name. Many objects share one name, so give each a `_DisplayName` such as "Shrine of Talos, Frostmoon Crag".
- **Extras:** variations (other references that count as the same entry), `_DisplayName`, `_Highlight`, `_Visibility`.
- The reference doesn't need to be persistent. Completionist reads non-persistent ones from the plugin itself, so you don't need an extra plugin that makes them persistent.
- **Fishing spots:** a reference placed from one of the Fishing Creation's fishing spot objects (stream, lake, arctic or cave), by any mod, gets a "Find the fishing spot in …" button automatically.
  If the entry is just called "Fishing Spot", the button names the place it's in. There's nothing extra to set.

```ini
[Shrines]
Enabled = true
Type = 9
DisplayOnPage = 1
SectionHeader_L = cTranslate_Header_Shrines
FormIDs = <<<LIST
0x000880, ; Shrine of Talos
0x000881, ; Fishing Spot
LIST
0x000880_DisplayName = cTranslate_Shrine_Crag
0x000880_Highlight = cTranslate_Hint_ShrineCrag
```

---

## Quests

Quests work differently from the other Types. Two things are needed:

1. **One Type 5 section** on the tab where the quests should appear ([The Types, one by one](Addon-Types-and-Quests#the-types-one-by-one)).
2. **One section per quest.** A section with an `EditorID` setting is a quest. It needs no `Type`.

Quests Completionist already tracks itself are skipped.

### Settings for every quest

| Setting | Needed? | What it does |
|---|---|---|
| `Enabled` | **Yes** | `true` to load this quest. |
| `DisplayOnPage` | **Yes** | The tab with your Type 5 section. |
| `EditorID` | **Yes** | The quest's Editor ID, as shown in xEdit or the Creation Kit. |
| `UUID` | **Yes** | A name for this quest that no other addon uses, e.g. `AuthorModName_Quest01`. Saves remember completed quests by it, so **never change it** after you release the addon. |
| `QuestName` | **Yes** | Translation key for the quest's name. |
| `HighlightText` | **Yes** | Translation key for the hint, e.g. `Quest giver: Jarl Balgruuf. Needs level 10.` |
| `QuestType` | **Yes** | Which group it goes in: `0` = Main, `1` = Side, `2` = Radiant / repeatable. |
| `CompletionType` | **Yes** | How it's completed: `0`, `1` or `2`. See below. |
| `InstallCondition` | No | Only load this quest when a condition is met ([Install conditions](Addon-Reference#install-conditions)). |
| `Visibility` | No | Which drop-down option shows this quest: `1` for option 1, and so on ([The filter drop-down](Addon-Reference#the-filter-drop-down)). |

### CompletionType 0: the normal way

The quest counts as done when the game marks it completed (or failed). Most quests use this.

```ini
[Quest - The Frozen Vault]
Enabled = true
DisplayOnPage = 2
UUID = Faen_Bloodchill_Quest01
EditorID = MyModVaultQuest
QuestName = cTranslate_QuestName01
HighlightText = cTranslate_QuestText01
QuestType = 0
CompletionType = 0
```

### CompletionType 1: at a quest stage

For quests that never get the "completed" flag, or that are done before they formally end.

| Setting | What it does |
|---|---|
| `StageType` | `1` = done once the quest has gone **past** `Stage`. `2` = done once `Stage` itself is **done**. |
| `Stage` | The stage to check. |
| `OptionalStage` | A second stage that also counts, for quests with two endings. `0` if not needed. |

```ini
[Quest - Ending Either Way]
Enabled = true
DisplayOnPage = 2
UUID = Faen_Bloodchill_Quest02
EditorID = MyModChoiceQuest
QuestName = cTranslate_QuestName02
HighlightText = cTranslate_QuestText02
QuestType = 1
CompletionType = 1
StageType = 2
Stage = 200
OptionalStage = 210
```

### CompletionType 2: repeatable quests

Counts how many times a radiant quest is finished, and completes after a number of times.

| Setting | What it does |
|---|---|
| `RadiantStage` | Each time the quest reaches this stage, it counts once. **Needed** (not for favour quests). |
| `TimesRequired` | How many times it must be done: `1` to `9`. Or one of the player's own radiant settings, so the player decides: `10` fishing, `11` favours, `12` bounties, `13` College, `14` Companions, `15` Dark Brotherhood, `16` Dawnguard, `17` Thieves Guild, `18` Legacy of the Dragonborn, `19` Vigilants, `20` Blades. |

```ini
[Quest - Wolf Hunt]
Enabled = true
DisplayOnPage = 2
UUID = Faen_Bloodchill_Quest03
EditorID = MyModRadiantHunt
QuestName = cTranslate_QuestName03
HighlightText = cTranslate_QuestText03
QuestType = 2
CompletionType = 2
RadiantStage = 100
TimesRequired = 3
```

### Favour quests

Some favours have no quest stage to watch: selling crops, giving a beggar gold, buying someone a drink.
For these, add the settings below to a CompletionType 2 quest. Completionist then watches the NPC instead of the quest.

| Setting | What it does |
|---|---|
| `isGenericFavorQuest` | `true`. |
| `GenericFavorQuestType` | `0` = selling to the NPC (crops, ore, firewood). `1` = giving the NPC gold (beggars). `2` = giving the NPC an item from a list (drinks, gifts). |
| `BaseFormID` | The NPC's actor base FormID, written as in [Write the FormID without the load order](Addon-Reference#write-the-formid-without-the-load-order). |
| `PluginFileName` | The plugin that NPC comes from. |
| `validItemsFormID` | Type `2` only: the FormID of the form list (`FLST`) of items that count. |
| `validItemsFileName` | Type `2` only: the plugin that form list comes from. |
| `TimesRequired` | As above. |

```ini
[Quest - A Drink for Old Hrolf]
Enabled = true
DisplayOnPage = 2
UUID = Faen_Bloodchill_Quest04
EditorID = MyModFavorDrink
QuestName = cTranslate_QuestName04
HighlightText = cTranslate_QuestText04
QuestType = 2
CompletionType = 2
TimesRequired = 1
isGenericFavorQuest = true
GenericFavorQuestType = 2
BaseFormID = 0x000890
PluginFileName = MyMod.esp
validItemsFormID = 0x000891
validItemsFileName = MyMod.esp
```

Leave `BaseFormID` out of quests that aren't favour quests. Completionist finds the quest by its `EditorID`.


---

<table width="100%"><tr><td align="left">← [Addon Reference](Addon-Reference)</td><td align="right">[Addon Text and Testing](Addon-Text-and-Testing) →</td></tr></table>
