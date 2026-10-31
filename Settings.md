# Settings

Open Settings with the **cog** at the top right of the window.

<img src="https://raw.githubusercontent.com/wiki/Faen668/Completionist-NG/images/settings.jpg" alt="Settings" width="100%">

- Changes apply **straight away**.
- They're saved to `Documents\My Games\Skyrim Special Edition\SKSE\Completionist.ini` when the window closes, so they're the **same in every save** and survive updates.
- **Point at any setting** and the panel at the bottom explains what it does.

Settings are split into tabs. Here's what's on each one.

---

## Window

How the window looks and opens.

| Section | Settings |
|---|---|
| **Appearance** | **Theme** (see [Themes](Themes)) · **Text and interface scale** · **Window width** and **height** · **Background opacity** |
| **Layout** | **Entries per row** (Automatic fits up to four columns) · **Description panel height** · **Reopen on the last page viewed** · **Hide completed entries by default** |
| **Controls** | **Open key** · **Controller open buttons** · **Cell Scanner key** · **Cell Scanner (controller)** · **Controller buttons** (Xbox, PlayStation, Nintendo Switch or Steam Deck names and symbols) |
| **On Screen** | **Print Screen includes Completionist** · **Show the screenshot button** · **Keep the Cell Scanner on screen** · **Pause the game while open** · **Completionist on the Journal's System tab** |
| **Help** | **Take the tour** · **Reset to defaults** |

> **Changing a key:** click it, then press the new key. **Esc** cancels, **Delete** leaves it unbound. For a controller combo, hold one button and press another. Keep either a key or a combo bound, or nothing will open Completionist (the Journal entry still will).

## General Settings

<img src="https://raw.githubusercontent.com/wiki/Faen668/Completionist-NG/images/settings-general.jpg" alt="General Settings" width="100%">

| Setting | What it does |
|---|---|
| **Radiant quests** | Pick a kind of radiant quest (favours, bounties, Companions, Thieves Guild, …), then set **how many times** its quests must be done before they show as completed. |
| **I hate reading books** | Books count as soon as you pick them up, not when you read them. |
| **Dawnguard faction** | Show the quests for the side you joined in *Bloodline*: Dawnguard or Vampires. |
| **Legacy of the Dragonborn start** | Add the start quests for the new life you chose. Shows *Not installed* without LotD. |

## Notifications

<img src="https://raw.githubusercontent.com/wiki/Faen668/Completionist-NG/images/settings-notifications.jpg" alt="Notifications" width="100%">

| Section | Settings |
|---|---|
| **On Screen** | **Completionist's own notifications** · **New notifications** at the top or bottom · **Position** · **Place on screen** |
| **Notification Settings** | **Item**, **Book**, **Special** and **Startup** notifications on or off · **Notification colour** |

See [Notifications and the On-Screen Panel](Notifications-and-the-On-Screen-Panel).

## HUD Settings

<img src="https://raw.githubusercontent.com/wiki/Faen668/Completionist-NG/images/settings-hud.jpg" alt="HUD Settings" width="100%">

| Section | Settings |
|---|---|
| **Main HUD (New / Found Items)** | The **crosshair tag** text ("Need It!", "Got It!") and colour. |
| **Menu Mode (New / Found Items)** | How tracked items' names look in item lists: a **format** (colour, a mark before or after the name), the **prefix** mark, and the **colour**. |
| **Item Icons** | **Show item icons**, which ones (**Still needed**, **Already found**, **Museum**), **Icon size** and **Icon opacity**. |
| **Completionist Sort** | The order of each group in the COMPLETIONIST sort, and **Group bands**. |

Click any colour to open the colour picker: swatches, or pick your own hue, saturation and brightness.

<img src="https://raw.githubusercontent.com/wiki/Faen668/Completionist-NG/images/colour-picker.jpg" alt="The colour picker" width="100%">

See [Item Icons and Crosshair Tags](Item-Icons-and-Crosshair-Tags).

## UI Settings

<img src="https://raw.githubusercontent.com/wiki/Faen668/Completionist-NG/images/settings-interface.jpg" alt="UI Settings" width="100%">

| Section | Settings |
|---|---|
| **Map Marker Settings** | **Quest Markers (Radius)**: how close you have to get to a tracked place, person or item before its marker is done. **Quest Markers (Clear All)** removes every marker you've placed from the pages. |
| **Completion Log Settings** | **Coloured Log Entries**, a colour each for **Quest**, **Item**, **Book** and **Special** entries, and **Log Entry Time Prefix**. |
| **Pictures** | **Pictures of items**: shows each item's own model next to it on item pages, the ingredient pages and the Mixing Station, drawn from the game with your mesh and texture mods. **Prepare every picture** draws them all now; **Redraw every picture** draws them again after you change mesh or texture mods. |

<table>
<tr>
<td width="50%"><img src="https://raw.githubusercontent.com/wiki/Faen668/Completionist-NG/images/pictures-offer.jpg" alt="Prepare pictures"><br><sub>Turning pictures on offers to prepare them all.</sub></td>
<td width="50%"><img src="https://raw.githubusercontent.com/wiki/Faen668/Completionist-NG/images/pictures-progress.jpg" alt="Preparing pictures"><br><sub>It takes a minute or two, and you can cancel it.</sub></td>
</tr>
</table>

Pictures are **off** by default. Each one is drawn the first time it's needed, which can slow the first visit to a long page; preparing them all at once avoids that. They're kept for next time.

## Cell Scanner

<img src="https://raw.githubusercontent.com/wiki/Faen668/Completionist-NG/images/settings-cellscanner.jpg" alt="Cell Scanner settings" width="100%">

- **Excluded Cells**: every cell you've left out of the scanner. **Remove** puts one back.
- **Excluded References**: items and containers you've left out, in the cell you're in.

The scanner's own options (range, what to leave out, pinning) are in the scanner itself, under **Scanner options**. See [Cell Scanner](Cell-Scanner).

## Completion Log

<img src="https://raw.githubusercontent.com/wiki/Faen668/Completionist-NG/images/settings-log.jpg" alt="Completion Log" width="100%">

Everything you've found, day by day. Pick a **date** to see what you found then.

## Museum Mode

Only with **Legacy of the Dragonborn**. Turns museum mode on, sets the museum crosshair tags' text and colours, and **Treat Occupied as Displayed**.

## Achievements

<img src="https://raw.githubusercontent.com/wiki/Faen668/Completionist-NG/images/settings-achievements.jpg" alt="Achievements settings" width="100%">

| Setting | What it does |
|---|---|
| **Show the Achievements page** | Off hides the page. |
| **This save's progress** | How far this save is towards each one. |
| **How to get it** | A tip for each one. Some name places and people from the quests. |
| **How rare it is** | How many players have each one, from Steam. |
| **Missable warnings** | Marks the ones a choice or a death can lock you out of. |

## Ingredients

<img src="https://raw.githubusercontent.com/wiki/Faen668/Completionist-NG/images/settings-ingredients.jpg" alt="Ingredients settings" width="100%">

| Setting | What it does |
|---|---|
| **Show the Ingredients page** | Off hides the page. |
| **Name effects not learnt yet** | Shows effects you haven't discovered, and which ingredients carry them. Off keeps them hidden until you learn them, like in the game. |

---

## Settings that are only in the file

A few settings aren't in the window. Change them in `Completionist.ini` (with the game closed):

| Setting | What it does |
|---|---|
| `TrackedEntityTypes` | Which kinds of things patches track, as a list of numbers: `0` items, `1` books, `2` locations, `3` enchantments, `4` shouts, `5` quests, `6` fish, `7` player homes, `8` pets, `9` interactable objects. Default: all of them, `0,1,2,3,4,5,6,7,8,9`. Leave a number out and patch sections of that kind are skipped. |
| `RestrictBooksToTomesAndSkillBooks` | Only track spell tomes and skill books, not every book and note. |
| `Log_All_Patch_Installs` | Writes what every patch loaded, and why anything was skipped, to `Completionist.log`. Handy for patch authors. |
