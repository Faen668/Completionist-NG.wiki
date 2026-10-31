# FAQ and Troubleshooting

## Common questions

<details>
<summary><b>Does it need an MCM, SkyUI or Papyrus scripts?</b></summary>

No. Everything is in the SKSE plugin and its own window. SkyUI is only needed for the icons and sort in item lists.
</details>

<details>
<summary><b>Is my progress the same in every save?</b></summary>

No: what you've found is kept **in each save**, so each character has their own. Your **settings** are the same everywhere (they're in `Completionist.ini` in My Games).
</details>

<details>
<summary><b>I did something before installing Completionist. Will it count?</b></summary>

Quests the game has marked complete, locations you've discovered, words you've learnt and enchantments you know are read from your save and count straight away. Items picked up before Completionist was installed can't be known, so tick those off by hand with **Mark as complete** on their row.
</details>

<details>
<summary><b>Can I add a mod that has no patch?</b></summary>

Yes. Patches are two plain text files, no coding needed. The [Dev Kit](Dev-Kit) shows you how, and an xEdit script writes a first draft for you.
</details>

<details>
<summary><b>Does it work on the Steam Deck?</b></summary>

Yes. The window fits a Deck's screen, works fully with its controls, and can show Steam Deck button names (**Settings > Window > Controller buttons**).
</details>

<details>
<summary><b>Does it affect performance?</b></summary>

It's a native SKSE plugin with no Papyrus scripts running in the background. If you turn on item pictures, prepare them once in Settings so long pages don't draw them the first time they open.
</details>

<details>
<summary><b>Why won't my Steam achievements unlock?</b></summary>

Mods switch Skyrim's achievements off. Completionist's Achievements page still shows your progress. To unlock them on your account, use [Achievements Mods Enabler](https://www.nexusmods.com/skyrimspecialedition/mods/245) or SSE Engine Fixes.
</details>

---

## Something's wrong

| Problem | Try this |
|---|---|
| **Home does nothing** | Check SKSE is running (launch through `skse64_loader.exe` or your mod manager's SKSE entry) and Address Library is installed. Then open the Journal's **System** tab: if *Completionist* is there, the key has been changed or unbound; set it again in **Settings > Window**. |
| **"Completionist" isn't in the Journal** | It can be hidden in **Settings > Window > Completionist on the Journal's System tab**. |
| **A patch's page is missing** | The mod it's for must be in your load order. The patch's files must be in `Data\SKSE\Plugins\CompletionistData\Addons\` and `...\Translations\`. Restart the game after installing. |
| **Text shows as `cTranslate_…` or `$Something`** | A translation file is missing or out of date. Reinstall Completionist, or the patch whose text is missing. |
| **Something I found isn't ticked** | Check the row's details: some things need reading, activating or a quest stage, not just picking up. You can always **Mark as complete** by hand. |
| **The Cell Scanner misses something** | It may be excluded (**Scanner options > Exclusions**, or a cell or item you excluded: see **Settings > Cell Scanner**). Outside, try a larger **Exterior range**. Press **Rescan**. |
| **The window is too big or too small** | **Settings > Window**: Text and interface scale, Window width and height. **Reset to defaults** puts everything back. |
| **The on-screen panel covers my HUD** | Move notifications with **Settings > Notifications > Place…**, or turn the panel off in **Settings > Window**. |
| **The world keeps moving while the window's open** | Turn on **Settings > Window > Pause the game while open**. |
| **Settings didn't save** | They're written when the window closes. Check `Documents\My Games\Skyrim Special Edition\SKSE\Completionist.ini` isn't read-only. |

---

## Reporting a bug

Open an issue on [GitHub](https://github.com/Faen668/Completionist-NG/issues) or post on [Nexus Mods](https://www.nexusmods.com/skyrimspecialedition/mods/46358?tab=bugs). Please include:

- your **Skyrim version** and **SKSE version**,
- your **Completionist version** (shown at the top of **Settings**),
- your **mod list** (or the mods that seem involved),
- `Completionist.log` from `Documents\My Games\Skyrim Special Edition\SKSE\`,
- a **crash log**, if it crashed,
- the **steps** that make it happen.

A screenshot helps too. Turn on **Settings > Window > Print Screen includes Completionist** so it shows the window.
