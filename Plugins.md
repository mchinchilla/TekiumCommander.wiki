**English** · [Español](Plugins-y-modulos)

# Plugins

Much of what TekiumCommander does comes from plugins that ship with it:

| Plugin | What it adds |
|---|---|
| Archives | Opening `.zip`, `.7z`, `.rar` and tar archives; packing into ZIP, TAR, TAR.GZ and TAR.BZ2 |
| SFTP | `sftp://` servers |
| Text viewer | F3 on text files |
| Image viewer | F3 on PNG, JPEG, GIF, BMP, WebP and ICO |
| PDF viewer | F3 on PDF documents |
| Word viewer | F3 on `.docx` |
| Markdown viewer | F3 on `.md` |
| Workbook viewer | F3 on `.xlsx` |
| Presentation viewer | F3 on `.pptx` |

You do not need to do anything with them: they are part of every download.

## How they behave

- **They load right after the window appears**, so they never slow down startup. Until they are in (usually a
  fraction of a second), Enter on a file does nothing yet (archives are not recognized until then), and a tab saved inside an archive or on a server shows a local folder. As soon as the plugins are in, the tab goes
  back where it was.
- **They only run for what concerns them.** The archives plugin does nothing until you open an archive, and a viewer
  only reads a file you press F3 on.
- **Each plugin is isolated.** A plugin that fails to load is skipped and the rest of the app works without it.

When the app needs a plugin that is not there (because it was removed or failed to load), you see messages such as
"No installed module can open … locations." or "No installed viewer can show this file."

## Adding a plugin

Plugins are folders. Besides the ones included next to the program, the app also loads plugins from the `plugins`
folder inside your [data folder](Installation#where-your-data-is-kept), one subfolder per plugin.

- A plugin there with the same identity as an included one is not loaded: the included code always wins.
- A plugin must be built for the plugin interface of your copy of the app. That interface is still at version 0.x and
  changes often, so a plugin built for another version of it is refused.

There is no plugin catalog or manager in the app yet. Writing plugins is a developer topic: see the
[repository](https://github.com/mchinchilla/TekiumCommander) and its design documents.
