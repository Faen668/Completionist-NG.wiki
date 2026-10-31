# Translating Completionist

All of Completionist's text, from the window to every quest description, is in four plain text files. You can translate it without touching any code.

## The files

They're in `Data\SKSE\Plugins\CompletionistData\Translations\`:

| File | What's in it |
|---|---|
| `Completionist_Translations_N.txt` | Quest **names**. |
| `Completionist_Translations_D.txt` | Quest **descriptions**: quest giver, location, overview, what's missable. |
| `Completionist_Translations_M.txt` | Shout word locations, Stones of Barenziah, the completion log, notifications, dragons, ingredients, achievements, the guided tour and most of the window's text. |
| `Completionist_Translations_UI.txt` | The rest of the window: settings, labels and hints. |

Each file starts with a short **How to translate** note.

Addons have their own .txt files in the same folder. Translate those the same way. See [Addon Text and Testing](Addon-Text-and-Testing#the-translation-file).

## The rules

Every line is **a key, a TAB, a `|`, then the text**:

```
UI_Close				|Close
UI_HideCompleted		|Hide completed
UI_Cell_Count{}			|{} to find
LogPrefix_Tra			|Trained with: 
```

1. **Change only the text after the `|`.** Never change the key in front of it.
2. **Keep the TAB** between the key and the `|`. A key ends at its first TAB. Several TABs are fine; spaces are not.
3. **`\n` is a line break.** Keep each one where it is. A value must stay on one line.
4. **`{}` is filled in by Completionist** with a number or a name. Keep every `{}`, in the order the sentence needs them.
5. **Keep a space at the end** where there is one. Some texts, such as `Trained with: `, have a name put straight after them.
6. **Keep `~~~ Name ~~~` headings** exactly as they are.
7. Lines starting with `-` are notes and are skipped. The order of lines doesn't matter.
8. **Translate the labels** in quest descriptions too: *Quest Giver*, *Location*, *Overview*, *Missable*, *NOTE*.

> **Tip:** Set your editor's tab width to **4** and the `|` columns line up. Turn off any setting that changes tabs to spaces or trims spaces at the ends of lines. Save as **UTF-8**.

## Testing

1. Put your translated files in the Translations folder, over the English ones.
2. Restart the game. The files are read at start-up.
3. Anything showing as a raw key (`UI_Something`, `$Something`) is missing or has lost its TAB.

## Sharing a translation

Upload your four files to Nexus Mods as a translation of Completionist, set to overwrite the originals. When Completionist updates, new keys may be added: compare your files with the new English ones and translate the new lines.
