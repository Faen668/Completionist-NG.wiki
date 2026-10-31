# Cell Scanner

The Cell Scanner shows everything **still to find in the area you're in**: lying around, in containers, or carried by someone. Each row tells you how far away it is, which way to go and, if you like, how far above or below you.

<div align="center">
<img src="https://raw.githubusercontent.com/wiki/Faen668/Completionist-NG/images/cell-window.jpg" alt="The Cell Scanner" width="70%">
</div>

## Opening it

- Press **End**, or
- press **Cell Scanner** at the top of the Completionist window.

A controller button combo can be set in **Settings > Window > Cell Scanner (controller)**.

## Reading the list

The list is split into groups:

| Group | What's in it |
|---|---|
| **Tracking** | Things you've put a quest marker on, and your pinned items. |
| **Lying around** | Loose in the world. |
| **In containers** | In a chest, urn, sack and so on. The container is named. |
| **Carried by others** | On a person or a body. Who has it is named. |

Each row shows the item's name, the page it belongs to, where it is, the **distance in metres** and an **arrow** pointing the way. With **Show height** ticked, items 2 m or more above or below you show that too (⌃ above, ⌄ below).

A **red hand** ✋ means taking it would be **stealing**.

## Following a quest marker

Select a row to put a **quest marker** on it, then follow your compass. The bar above the list shows your markers:

| Button | What it does |
|---|---|
| **Exclude from scans** | Leaves that item (or the container or person holding it) out of future scans. You can put it back in **Settings > Cell Scanner**. |
| **Clear marker** | Removes the marker you're looking at. |
| **Clear all** | Removes every marker. |

## The bar at the bottom

| | |
|---|---|
| **Keep on screen** | Shows the scanner in the corner while you play (below). See [Notifications and the On-Screen Panel](Notifications-and-the-On-Screen-Panel). |
| **Show height** | Shows how far above or below you each item is. |
| **Exclude this cell** | (Interiors.) Leaves this whole cell out of future scans, once you're done with it. |
| **Rescan** | Looks again. |

<div align="center">
<img src="https://raw.githubusercontent.com/wiki/Faen668/Completionist-NG/images/cell-panel.jpg" alt="The Cell Scanner on screen in game" width="45%"><br>
<sub>Kept on screen while you play.</sub>
</div>

## Scanner options

Click **Scanner options** to open them. They're in three tabs:

<table>
<tr>
<td width="33%"><img src="https://raw.githubusercontent.com/wiki/Faen668/Completionist-NG/images/cell-options-searching.jpg" alt="Searching"><br><sub><b>Searching</b></sub></td>
<td width="33%"><img src="https://raw.githubusercontent.com/wiki/Faen668/Completionist-NG/images/cell-options-exclusions.jpg" alt="Exclusions"><br><sub><b>Exclusions</b></sub></td>
<td width="33%"><img src="https://raw.githubusercontent.com/wiki/Faen668/Completionist-NG/images/cell-options-pinning.jpg" alt="Item Pinning"><br><sub><b>Item Pinning</b></sub></td>
</tr>
</table>

### Searching

**Exterior range (m)**: how far round you to look when you're outside. Inside, the whole cell is searched.

### Exclusions

Leave whole kinds of things out of the scan:

- Alchemy items, ingredients (including plants), armour, books and spell tomes, miscellaneous items, weapons.
- **Exclude Owned Items**: leaves out anything that taking would be stealing. This is checked item by item, so a chest can hold both free and owned things. Items owned by a faction you belong to count as yours.
- **Exclude Living People**: leaves out what living people carry. Bodies are still searched.

### Item Pinning

| Setting | What it does |
|---|---|
| **Item Pinning** | Lets you pin items from the pages. |
| **Use Quest Markers** | Puts a quest marker on a pinned item (or what's holding it) when you're in its cell. |
| **Visual Effect** | Makes a pinned item, or its container, glow so it's easy to spot. |
| **Notify When Nearby** | A notification when you walk into a cell with a pinned item in it. |
| **Sound** | Plays a sound when a pinned item is found. |
| **Clear** | Unpins everything. |

## Pinning items

Pinning is for the things you're hunting for. Press **Pin** on an item's row on its page. From then on, whenever you're in the same cell as it:

- it's listed under **Tracking** in the scanner,
- it **glows** (with *Visual Effect* on),
- it gets a **quest marker** (with *Use Quest Markers* on),
- and you get a notification (with *Notify When Nearby* on).

Your pins are shown in the pinned bar at the top of the window. **Unpin** or **Unpin all** there.

## Nothing to find

<div align="center">
<img src="https://raw.githubusercontent.com/wiki/Faen668/Completionist-NG/images/cell-empty.jpg" alt="Nothing left to find" width="55%">
</div>

*Nothing left to find here* means you've got everything in this cell. Outside it may say *Nothing left to find in range*: try a larger exterior range.

## Places left out by default

Some cells and containers are left out of the scan by default: Legacy of the Dragonborn's museum rooms, for example, or containers mods use for storage. The lists are in `Data\SKSE\Plugins\CompletionistData\Exclusions\Cell Scanner Exclusions\`. Mod authors can add their own: see [Cell Scanner Exclusions](Cell-Scanner-Exclusions).

The cells and items **you** exclude are listed in **Settings > Cell Scanner**, where you can put them back.
