**English** · [Español](Operaciones-con-archivos)

# File operations

Operations always go **from the active panel to the other one**, and act on the selected entries or, when nothing is
selected, on the entry under the cursor. The `..` row is never included. Each operation asks first, so a stray key
press does nothing by itself.

| Key | Operation |
|---|---|
| F5 | Copy |
| F6 | Move |
| Shift+F6 or F2 | Rename the entry under the cursor |
| F7 | New folder |
| F8 | Move to the trash |
| Shift+F8 | Delete permanently |
| Ctrl+Z (⌘Z on macOS) | Undo |

The same commands are on the function key bar and, if you turn it on, on the toolbar.

## Copy and move

F5 opens **Copy**, F6 opens **Move**: "Copy 3 items to:" with the other panel's folder already filled in and selected.
Press Enter to accept it, or type another folder. The target must be the full path of a folder that exists, on your disk or
on a server (`sftp://…`). If the target cannot be used (it does
not exist, or it is read-only), the dialog says why and lets you correct it.

Copying a folder copies everything inside it. Copying a folder into itself is refused.

You can copy **out of** an archive or a server and **to** a server. Archives are read-only: you can copy from them,
but not move out of them, delete inside them or copy into them. Use [Pack](Archives#packing-altf5) to create an archive.

Symbolic links inside a copied folder are skipped for now and listed in the report at the end.

## New folder

F7 asks for the **Name of the new folder** and creates it in the active panel. The cursor lands on it.

## Rename

Shift+F6, as in Total Commander, or F2, as in Windows Explorer and Linux file managers, renames the entry under the cursor, a file or a folder, in its folder. So does the toolbar's **Rename** button. Marks are not
used and stay as they are; on `..` nothing happens.

- The dialog shows the current name with only the part before the extension selected: in `notes.txt`, `notes`. What
  you type replaces it and `.txt` stays. A folder's name is selected whole.
- **Enter** renames; with the name unchanged it does nothing. Changing only the case (`readme.md` → `README.md`) is a
  rename too.
- A name that cannot be used (empty, with `/`, or on Windows ending in a dot or a space) is asked again, with the
  reason below the box.
- **A name already taken is refused**, never overwritten, and the report says so.
- The cursor stays on the renamed entry, and if the other panel was inside a renamed folder, it follows it.
- Ctrl+Z (⌘Z) gives the old name back.

Renaming works on your disk and on servers, not inside archives. On USB drives formatted FAT or exFAT, changing only
the case is refused with "Something else already has that name."; rename through another name.

## Delete: trash or permanent

- **F8 moves the selection to the trash** ("Move 3 items to the trash?"). Enter confirms. It can be undone.
  - On macOS it uses the Finder's Trash. On Linux it uses the desktop's trash (the freedesktop.org standard), the one
    your file manager shows.
  - **On Windows, the Recycle Bin is not supported yet.** F8 then offers to delete permanently instead (see below).
  - On a server, an external drive without a trash, or another location without one, F8 also offers to delete
    permanently, only for the entries that could not go to the trash.
- **Shift+F8 deletes permanently**, without going through the trash. This cannot be undone. For safety the default
  choice is **Cancel**: Enter does not confirm it, you have to click **Delete permanently**.

## When a name already exists

If an entry with the same name is already in the target folder, a dialog **Already exists** shows both files, with
size and date (**Existing** and **Incoming**), and offers:

| Choice | What happens |
|---|---|
| **Overwrite** | The incoming file replaces the existing one |
| **Overwrite if older** | Replace only if the existing file is older than the incoming one |
| **Skip** | Leave this one alone (Enter chooses this) |
| **Keep both** | Copy the incoming file under a new, free name |
| **Cancel operation** | Stop here |

Tick **Apply to all conflicts** to use the same answer for the rest of the operation.

A folder that meets a folder of the same name is merged. A file is never overwritten by a folder, or a folder by a
file.

Copies are written under a temporary name and only take their real name once complete. A cancelled or failed copy
never leaves a half-written file with the real name.

## Progress and cancelling

While an operation runs, a strip above the function keys shows what it is doing (**Copying**, **Moving**…), a progress
bar, how many files are done, and the current path. It first counts what it has to do (**Counting…**), then works.
**Cancel** stops it; what was already done stays done and can be undone.

Operations run one after another, in the order you started them. You can keep browsing while they run.

If you close the app while an operation is running, it asks first: **Cancel and quit** stops the operation cleanly and
closes. By default (Enter) the operation goes on.

## When something goes wrong

If an operation could not handle every entry, a report lists each problem on its own line: entries that failed (for
example "Permission denied." or "Not enough space at the target."), entries that were left alone, and changes that
could not be undone. If the connection to a server is lost, the operation stops and the report says so at the top.

## Undo

Ctrl+Z (⌘Z) undoes the most recent operation. Press it again to undo the one before, up to 32 operations back. The
toolbar's **Undo** button is greyed out when there is nothing to undo.

Undo:

- deletes the copies it made (only if they have not changed since),
- moves moved entries back and gives renamed ones their old name,
- removes the folders it created if they are still empty,
- brings entries back from the trash.

Two things cannot be undone, and the report says so when it happens: **overwriting a file** (the replaced file is not
kept) and **permanent deletion**.

Undo does not touch anything that changed after the operation: such entries are left alone and listed.
