# The Completionist Window

<img src="https://raw.githubusercontent.com/wiki/Faen668/Completionist-NG/images/window-overview.jpg" alt="The Completionist window" width="100%">

The window has five parts:

| Part | What it's for |
|---|---|
| **Header** (top) | **Find**, **Cell Scanner**, your overall progress, the **Settings** cog and **Close**. |
| **Pinned bar** | The items you've pinned. Only shows when something is pinned. |
| **Sidebar** (left) | Every page, grouped, each with its own progress bar. |
| **Page** (middle) | The page you picked, or the Overview. |
| **Details** (bottom) | About the row you point at. |

On a controller, a bar along the bottom shows what each button does. It changes as you move round the window.

---

## The Overview

With no page open you see the Overview:

- **Group totals** at the top: Quests, Collections, Locations, Patches and Achievements, each with a percentage.
- **Closest to complete**: the pages you're nearest to finishing. Select one to open it.
- **Recently found**: your last finds, with the day and time.

## The sidebar

Pages are grouped into **Story Quests**, **Towns & Cities**, guild and faction quests, **Collections**, **Locations**, **Patches** (one page per installed patch) and **Achievements**. Each shows *found / total* and a bar.

Double-click the grip between the sidebar and the page to **fold the sidebar away** and give the page more room. Double-click it again to bring it back.

## A page

<img src="https://raw.githubusercontent.com/wiki/Faen668/Completionist-NG/images/stones.jpg" alt="A collection page" width="100%">

Every page has the same tools along the top:

| Tool | What it does |
|---|---|
| **Filter…** | Type part of a name to show only the rows that match. |
| **Hide completed** | Hides what you've already found, so only what's left shows. |
| **Order** | *Default order*, *Sort by name*, or *Needed first*. |
| **Progress bar** | How far you've got on this page. |
| **Tabs** | Some pages are split into tabs (Ingredients, Dragons, Skill Trainers, many patches). |
| **Drop-down** | Some patch pages have a filter drop-down, e.g. to show only the questline you're following. |

A row with a filled diamond ◆ is found; an empty one ◇ is still to find.

### Buttons on a row

Depending on the page, the button at the end of a row does one of these:

| Button | Where | What it does |
|---|---|---|
| **Mark as complete** | Quests, and any entry | Ticks it off by hand, for things the game didn't count (for example done before you installed Completionist). Click it again to undo. Quests the game itself completed can't be undone here. |
| **Pin** | Items | Pins the item: it shows in the pinned bar, glows, and gets a quest marker when you're in the same cell as it. See [Cell Scanner](Cell-Scanner#pinning-items). |
| **Track location** | Locations, NPCs, fishing spots | Puts a quest marker on it so you can follow your compass there. **Stop tracking** removes it. |

Some buttons ask you to **click again to confirm**, so a stray click doesn't change anything.

## The details panel

Point at a row and the bottom panel tells you about it: where to find it, who gives the quest, what it needs, which word wall teaches a shout word, and so on. **Click** a row to keep its details showing while you scroll.

- **Drag** the grip on the panel's top edge to make it taller or shorter.
- **Double-click** the grip to fold it away or bring it back.
- On a controller, **Y** fits the panel to its text, and holding **Y** folds it.

You can set its usual height in **Settings > Window > Description panel height**.

## Quest pages

<img src="https://raw.githubusercontent.com/wiki/Faen668/Completionist-NG/images/main-quests.jpg" alt="The Main Quests page" width="100%">

Quests are split into **Main**, **Side**, **Radiant** and **Completed**. Select a quest to read who gives it and anything worth knowing before you start.

Some quest pages depend on a choice you make in the game:

- **Main Quests (CW)** fills in once you join a side in the Civil War.
- **Dawnguard** quests follow the faction you join in *Bloodline*.
- **Legacy of the Dragonborn** start quests follow the start you chose.

You set the last two in **Settings > General Settings > Faction & Start Settings**.

**Radiant** (repeatable) quests count as done after you've finished them a number of times. You choose how many, per kind (favours, bounties, Companions, Thieves Guild, …), in **Settings > General Settings > Radiant quests**.

## Find

<img src="https://raw.githubusercontent.com/wiki/Faen668/Completionist-NG/images/find.jpg" alt="Find" width="100%">

**Find** (top left, or **View** on a controller) searches every quest, collection, location and patch page at once. Type part of a name, then select a result to jump straight to it on its page.

- Narrow it to one group with the drop-down next to the search box.
- Tick **Ignore completed** to leave out what you've already found.
- It shows the first 500 results. Type more of the name to narrow it down.

## The pinned bar

When you've pinned items, a bar under the header shows the first one (and *+N more*). **Go to page** opens its page, **Unpin** removes it, **Unpin all** removes them all.

## Screenshots

Skyrim's own Print Screen is taken before Completionist draws, so it never shows the window. With **Settings > Window > Print Screen includes Completionist** on, Print Screen also saves one with the window in it, and copies it to the clipboard ready to paste. You can also turn on a **Screenshot** button next to Close.

Screenshots go to `Documents\My Games\Skyrim Special Edition\SKSE\Completionist\Screenshots\`.
