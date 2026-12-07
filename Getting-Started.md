**English** · [Español](Primeros-pasos)

# Getting started

## The window

From top to bottom:

- **The top strip.** On the left, the toolbar if you turned it on (it is hidden at first, see [Settings](Settings)).
  On the right, the **Hidden files** check box, the language list and the Settings button (the gear).
- **Two panels**, side by side. Each one has:
  - the **path box** with the folder's full path, and the **Filter** box next to it;
  - the column headers **Name**, **Ext**, **Size** and **Modified**;
  - the list of entries, with a `..` row at the top to go up;
  - a status line at the bottom: how many folders and files there are, how many are selected, the text you are typing
    to find a name, or a problem with the folder.
- **A progress strip**, only while an operation runs, with its **Cancel** button.
- **An update strip**, only when a new version has been downloaded (see [Installation](Installation#updates)).
- **The function key bar**: **F3 View**, **F5 Copy**, **F6 Move**, **F7 New folder**, **F8 Delete** and **F10 Quit**.
  You can click them too. **F4 Edit** is shown but not available yet.

One panel is **active**: it is highlighted and the keyboard works on it. The other one is the **target**: copy and
move send items there.

## Moving around

| Key | What it does |
|---|---|
| ↑ ↓ | Move the cursor |
| Page Up / Page Down | Move the cursor one screen |
| Home / End | First / last entry |
| Enter | Open the folder or archive under the cursor; any other file opens in its usual application |
| Backspace | Go up one folder (the same as Enter on `..`) |
| Alt+← / Alt+→ (⌥← / ⌥→ on macOS) | Back / forward in this panel's history |
| Tab or Shift+Tab | Make the other panel active |
| Ctrl+R (⌘R on macOS) | Read the folder again |

A double click does the same as Enter. Clicking anywhere in a panel makes it the active one.

**Opening a file in its application:** Enter or a double click on a file on your disk hands it to the application your
system uses for it, the same as in Finder or Explorer. Archives are the exception: they open inside the panel (see
[Archives](Archives)). Files inside an archive or on an SFTP server cannot be opened this way yet; use F3 to view them,
or copy them to your disk first. If the system has no application for a file, a message tells you.

**Panels follow changes by themselves.** When another program (a terminal, Finder, a download) adds, deletes or changes
files in a folder on your disk, the panel showing it updates within a fraction of a second. The cursor, the marks and
where you have scrolled stay put. If the folder itself is deleted, the panel moves up to the nearest folder that still
exists. While TekiumCommander runs an operation or asks you something, panels wait, and catch up when it ends.

Inside archives, on SFTP servers and on some network drives nothing tells the panel about changes: press Ctrl+R (⌘R)
to read the folder again.

## Sorting

Click a column header to sort by it; click it again to reverse the order. An arrow shows the current column and
direction. Folders always stay above files.

Names sort the way people read them: `file2` comes before `file10`, upper and lower case are not separated, and the
order follows your system's region settings (in Spanish, `ñ` comes after `n`). Compound extensions such as `.tar.gz`
are shown and sorted as one extension.

## Selecting several items

| Key | What it does |
|---|---|
| Insert | Select or unselect the entry and move down |
| Shift+↓ / Shift+↑ | Select or unselect and move (useful on Mac keyboards, which have no Insert key) |
| Space | Select or unselect without moving |

Selected entries are highlighted, and the status line says how many there are. Operations (copy, move, delete, pack…)
act on the selected entries or, if none are selected, on the entry under the cursor.

Going to another folder clears the selection. An entry that stops being visible (deleted, hidden by the filter or by
the hidden files switch) loses its selection, so an operation never acts on something you cannot see.

## Finding a name by typing

Just start typing while the list has the keyboard. The cursor jumps to the first name that **starts** with what you
typed. The text appears at the bottom of the panel, next to a magnifier icon, and is highlighted when nothing matches.

- Keys typed in quick succession add up; after a one-second pause the next key starts a new search.
- Pressing the same letter again (`b`, `b`, `b`) goes to the next name starting with it, wrapping around.
- Upper and lower case and accents are ignored, following your region's rules.
- While you are typing a name, Space adds a space and Backspace deletes the last character. Esc ends the search.

## Filtering the list

Type in the **Filter** box to show only some files:

- With `*` or `?` it is a pattern: `*.pdf`, `report-??.xlsx`.
- Without them, it shows the files whose name contains the text: `invoice`.

Case is ignored. Folders are always shown, so you can keep moving around with a filter on. Clear the box to see
everything again.

## The path box

Click the path box, type or paste a path and press Enter to go there. It also accepts server addresses such as
`sftp://ana@example.org/srv` (see [Remote servers](Remote-Servers)). A path is read relative to where the panel is: on a
server, `/srv` means the server's `/srv`; to go back to your disk from there, write `file://` before the path. If the
address cannot be used, the panel says why and stays where it was.

## Tabs

Each panel can hold several tabs, each with its own folder, history, selection, sorting and filter.

| Key | What it does |
|---|---|
| Ctrl+T (⌘T on macOS) | New tab in the active panel, in the same folder |
| Ctrl+W (⌘W on macOS) | Close the current tab (the last tab of a panel stays open) |
| Ctrl+Tab / Ctrl+Shift+Tab | Next / previous tab in the active panel (Ctrl on macOS too, since ⌘Tab belongs to the system) |

The tab strip appears above a panel only when it has more than one tab. Click a tab to show it, middle-click it to
close it. Hover over a tab to see its full path. A tab you come back to reads its folder again.

When you close the app, the tabs of both panels are remembered, including tabs inside archives and on servers, and
they reopen next time. Only the visible tab of each side is read at startup; the others wait until you show them.

## Hidden files

The **Hidden files** check box in the top strip shows or hides hidden entries: names starting with a dot on macOS and
Linux, and entries the system marks as hidden. The choice is remembered.

## The window itself

The window reopens where you left it, with the same size, and maximized if it was. If that place is no longer on any
screen (for example, a monitor was unplugged), it opens in the default position.
