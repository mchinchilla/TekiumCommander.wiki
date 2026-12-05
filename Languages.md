**English** · [Español](Idiomas)

# Languages

TekiumCommander includes **English** and **Spanish**.

## Choosing the language

Use the language list in the strip at the top of the main window. The change is immediate, without restarting, and
is remembered.

- **Same as system** (the first entry, and the default) follows your system's language. If there is no translation
  for it, the app uses English.
- Picking a language keeps it, even if your system's language changes later. Pick **Same as system** to go back to
  following the system.

The language only changes the interface's texts. Numbers, dates, sizes and the order of names always follow your
system's **region** settings, as in Finder or Explorer, so switching language never re-sorts a panel.

Keyboard shortcuts, paths and server addresses are the same in every language.

## Adding or fixing a translation

Translations are plain text files in the gettext `.po` format, one per language, named after the language code:
`es.po`, `fr.po`, `pt-BR.po`. The app reads them when it starts, so **adding a language needs no new build of the
app**.

1. Download [`lang/en.po`](https://github.com/mchinchilla/TekiumCommander/blob/main/lang/en.po) from the repository.
   English is the reference: every text has an entry there.
2. Save a copy named after your language, for example `fr.po`.
3. In the header at the top, set `Language:` to your language code, and `Plural-Forms:` to the rule for your language
   (the standard gettext rules, which follow CLDR; some languages have 3, 4 or 6 plural forms).
4. For each entry, write the translation in `msgstr`. Keep `msgctxt` and `msgid` as they are: `msgctxt` is the key the
   app looks for. Entries with plurals have `msgstr[0]`, `msgstr[1]`… one per plural form of your language.
5. Keep placeholders such as `{0}` and `{1}` in the translation: they become names, numbers or paths.
6. Put the file in the `lang` folder inside your [data folder](Installation#where-your-data-is-kept) (create the folder
   if needed), and restart TekiumCommander. Your language now appears in the list.

Good to know:

- A file in your data folder's `lang` takes the place of the included one with the same name, so you can correct the
  included Spanish without reinstalling.
- A text missing from a translation appears in English; the rest of the file still works.
- A regional file falls back to its language: with `es-MX` chosen and no `es-MX.po`, `es.po` is used.
- The interface is ready for right-to-left languages such as Arabic or Hebrew: the layout mirrors itself, while paths,
  sizes and dates keep their own direction.
- Gettext editors such as Poedit work with these files.

To share a translation with everyone, open a pull request that adds `lang/<code>.po` to the repository, or attach the
file to an issue.
