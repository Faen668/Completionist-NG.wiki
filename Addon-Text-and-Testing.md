# Addon Text and Testing

The translation file that holds your addon's words, how to test the addon, and fixes for common problems.

**On this page:** [The translation file](#the-translation-file) · [Testing your addon](#testing-your-addon) · [Common mistakes](#common-mistakes) · [Old settings you can delete](#old-settings-you-can-delete)

---

## The translation file

The .txt file turns each key from the .ini into the text the player sees.
Each line is: **the key, a TAB, a `|`, then the text.**

```
- Lines that start with a dash are notes. Completionist skips them.
cTranslate_MCMName	|Bloodchill Armoury 
cTranslate_PageName1	|Gear 
cTranslate_Header_Weapons	|Weapons: 
cTranslate_Hint_BloodchillBow	|Found on the altar in Frostmoon Crag. 
```

- The gap after the key must be a **TAB**, not spaces. Several TABs are fine.
  Many editors turn TABs into spaces, so check that setting.
- The text starts straight after the `|` and runs to the end of the line.
- **Spaces at the end of the text are kept.** Older addons end each line with a space, and that's fine. Take care that your editor doesn't remove or add them where they matter.
- Keys **do** care about upper and lower case, unlike the .ini.
- If a key is missing, the player sees the key itself, e.g. `cTranslate_PageName1`. That makes missing keys easy to spot.
- Trailing `:` and spaces on headings and tab names are removed in the window, so `Weapons: ` shows as "Weapons".
- Save the file as UTF-8. Start the file with a `-` note line: if your editor adds an invisible marker at the very start of the file, it then lands on a line Completionist skips.
- Keys must be unique in the file. If two .ini files share one .txt (`OverrideLocalisationFileName`), their keys must be unique across both.

To translate an addon, copy the .txt and change only the text after the `|`. Never change the keys.

---

## Testing your addon

1. Set `Log = true` in `[Completionist Patch Data]`.
   Or set `Log_All_Patch_Installs = true` in Completionist's settings file to log every addon.
   The settings file is `Completionist.ini` in `Documents\My Games\Skyrim Special Edition\SKSE\`.
2. Start the game and load a save.
3. Open `Completionist.log` in `Documents\My Games\Skyrim Special Edition\SKSE\`.
   For every entry it says what was added, or why it was skipped:
   plugin not found, condition not met, FormID not found, wrong kind of record, already tracked by Completionist.
4. Open the Completionist window and check your page. Missing text shows as the raw key.
5. Set `Log` back to `false` before you release the addon.

---

## Common mistakes

| Problem | Likely cause |
|---|---|
| The page doesn't show at all | `Enabled` is missing from `[Completionist Patch Data]`; `PluginFileName` is misspelled or has the wrong extension; the addon's `InstallCondition` failed; or every entry was skipped. |
| A list is missing | That section has no `Enabled = true`; its `Type` is turned off in the player's settings; or none of its FormIDs were found. |
| An entry is missing | The FormID still has the load order in front; it belongs to another plugin (add `*Plugin.esp`); the record is the wrong kind for the Type; or Completionist already tracks it. |
| A setting for one entry does nothing | The FormID in the setting isn't written exactly as in the list, e.g. `0x807_Highlight` for an entry written `0x000807`. |
| A comment changed a value | Comments must be on their own line, except after the comma in a FormIDs list. |
| Text shows as `cTranslate_…` | The key is missing from the .txt, is spelled differently (case matters), or the line uses spaces instead of a TAB. |
| Quests don't appear | There's no Type 5 section on that tab, or the quest's `DisplayOnPage` points to a different tab. |
| A quest's progress was lost | Its `UUID` was changed. |
| A filtered entry never shows | Its `_Visibility` number has no matching `DropDownMenu_Option_` number. Options start at 1. |
| The game crashes or misbehaves at start-up | A quest or Type 5 section has no `DisplayOnPage`, or it points to a tab that has no `PageName`. |

---

## Old settings you can delete

Older addons, and the xEdit script, still write some settings that Completionist no longer reads. They do no harm, and you can remove them:

- `axPlt`
- `PageCount` (Completionist counts the `PageName` settings instead)
- `PrependPageNumber` (only the old MCM menu used it)


---

<table width="100%"><tr><td align="left">← [Addon Types and Quests](Addon-Types-and-Quests)</td><td align="right">[Addon Template](Addon-Template) →</td></tr></table>
