**English** · [Español](Configuracion)

# Settings

Open Settings with the gear button at the top right of the window, or with **Ctrl+,** (**⌘,** on macOS). Changes apply
at once and are saved automatically; **Close** (or Enter, or Esc) closes the window.

## Window

How the window's background is drawn:

- **Solid** (the default);
- **Translucent**: you see what is behind the window;
- **Blurred**: what is behind the window, blurred.

A see-through window makes the system redraw what lies behind it, which can be felt on modest graphics. If the system
does not allow it (for example a Linux desktop without a compositor), the window stays solid and Settings says so.

## Corners

**Rounded** (the default) or **Square** corners for the panels, boxes, buttons and dialogs.

## Rows

The height of the rows in the panels: **Compact**, **Normal** (the default) or **Comfortable**.

## Toolbar

The toolbar is **hidden by default**. Turn it on here, or right-click the strip at the top of the window and choose
**Show the toolbar** (the same menu has **Hide the toolbar** and **Customize the toolbar…**, which opens Settings).

- **Show the toolbar**
- **Show labels**: icons with their names, or icons only. When the window is too narrow, labels are dropped from the end
  so the buttons still fit. Hovering a button shows its name and shortcut.
- **Buttons:** choose which buttons to show. They always appear in this order, in four groups:

| Group | Buttons |
|---|---|
| Navigation | **Back**, **Forward**, **Up**, **Refresh**, **Connections** |
| Operations | **Copy**, **Move**, **Rename**, **New folder**, **Delete** |
| Archives | **Pack**, **Unpack**, **Test** |
| Undo | **Undo** (greyed out when there is nothing to undo) |

The buttons do exactly what their keys do (see [Keyboard shortcuts](Keyboard-Shortcuts)), and the keyboard stays on the
file list after a click.

## Packing (macOS only)

Two check boxes, both on by default, that keep macOS's own files out of the archives you create:

- **Leave out .DS_Store files**
- **Leave out __MACOSX folders and ._ files**

See [Archives](Archives#macos-leaving-out-ds_store-__macosx-and-_-files). This section does not appear on Windows and
Linux.

## Updates

- **Look for updates once a day** (on by default): the app checks for a new release at most once a day, after it has
  started, and downloads it in the background.
- **Check now**: checks right away, even if the daily check is off.
- Below them, the current state: "Looking for updates…", "Version X is the latest.", the download progress, or why a
  check failed.

See [Installation › Updates](Installation#updates) for how an update is installed.

At the bottom of the window you can see which version you are running.

## Outside the Settings window

Two choices live in the strip at the top of the main window, always at hand:

- **Hidden files**: show or hide hidden entries in the panels.
- **The language list**: the language of the interface. **Same as system** follows your system's language. See
  [Languages](Languages).

Both are remembered between sessions.

## What else is remembered

Without any setting, the app also remembers the tabs of both panels and the window's position and size, and restores
them the next time it opens.

## The settings file

Everything is stored in `settings.json`, in your [data folder](Installation#where-your-data-is-kept). It is plain
JSON. A value the app cannot read is replaced by its default, and the rest of the file is kept. If the file cannot be
written, Settings warns that your changes last only until the app closes.
