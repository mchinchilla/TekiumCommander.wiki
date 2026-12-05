**English** · [Español](Archivos-comprimidos)

# Archives

## Browsing an archive

Press **Enter** (or double-click) on an archive to open it in the panel like a folder. Inside, everything works as in a
folder: move around, sort, filter, find by typing, view files with F3, and copy them out with F5. Backspace at the top
of the archive (or `..`) takes you back to the folder that holds it, with the cursor on the archive.

These formats can be opened:

| Format | File names |
|---|---|
| ZIP | `.zip` |
| 7-Zip | `.7z` |
| RAR | `.rar` |
| TAR | `.tar` |
| TAR + gzip | `.tar.gz`, `.tgz` |
| TAR + bzip2 | `.tar.bz2`, `.tbz2`, `.tbz` |
| TAR + xz | `.tar.xz`, `.txz` |

The archive is recognized by its name. An archive inside an archive opens the same way, and so does an archive on an
SFTP server.

Archives are **read-only** in the panel: you can copy out of them, but not delete or create anything inside them, copy
into them, or move entries out.

What cannot be opened:

- encrypted (password-protected) archives: the panel says "This archive is encrypted.";
- RAR archives split into several volumes;
- ZIP entries compressed with a method other than the usual ones (stored or Deflate): "This archive uses a format that
  cannot be read.";
- damaged archives: the panel says "This archive is damaged and cannot be read." Files read from ZIP, 7z and RAR
  archives are checked against their stored checksums, so a damaged file is reported instead of being handed to you as
  if it were good.

## Packing (Alt+F5)

Select what you want to pack and press **Alt+F5** (⌥F5 on macOS), or use the toolbar's **Pack** button.

The **Pack** dialog suggests an archive in the other panel's folder, named after the item you are packing (or after
the current folder when you pack several items). Choose the **Format:**

| Format | Creates |
|---|---|
| ZIP | `.zip` |
| TAR | `.tar` |
| TAR.GZ | `.tar.gz` |
| TAR.BZ2 | `.tar.bz2` |

Picking a format changes the suffix of the name; typing a name with one of these suffixes picks its format. 7z, RAR
and tar.xz can be opened but not created.

Before anything happens, the dialog tells you if the name does not end in a suffix that can be packed, if its folder
does not exist, or if the location is read-only. You can pack into a folder on a server too.

Good to know:

- Folders are packed with everything inside them, empty folders included. File dates and, on macOS and Linux, Unix
  permissions such as the executable bit are kept.
- Symbolic links are not packed yet; they are listed as skipped.
- The archive is written under a temporary name and only gets its real name when complete.
- If a file changes size while it is being packed, the archive is abandoned rather than stored with a broken entry.
- If an archive with that name already exists, you get the usual **Already exists** question. Replacing it cannot be
  undone; undoing the creation of a new archive deletes it.

### macOS: leaving out .DS_Store, __MACOSX and ._ files

On macOS, the system leaves files of its own next to yours: `.DS_Store` (how the Finder shows a folder), `._name` files
(extended attributes on drives that cannot store them) and `__MACOSX` folders (left by archives made with the Finder).
In an archive they are useless, and on Windows or Linux they look like junk.

In [Settings](Settings) › **Packing**, two check boxes, both on by default, leave them out of new archives:

- **Leave out .DS_Store files**
- **Leave out __MACOSX folders and ._ files**

What is left out is not reported as skipped. This section only exists on macOS; on Windows and Linux everything is
packed. Unpacking, copying and testing are not affected.

## Unpacking (Alt+F9)

Select one or more archives and press **Alt+F9** (⌥F9), or use the toolbar's **Unpack** button.

The **Unpack** dialog suggests the other panel's folder, with the check box **Into a folder named after each archive**:

- **On** (the default): each archive goes into its own folder, named after the archive without its suffix:
  `backup.tar.gz` → `backup`. This keeps files from different archives apart.
- **Off**: the contents go straight into the target folder.

Your choice is remembered until you close the app.

Unpacking is a copy: it has the same progress, conflict questions and undo as F5. No entry can end up outside the
target folder, whatever names the archive contains.

To extract only some files, open the archive with Enter, select them, and copy them with F5.

## Testing (Alt+Shift+F9)

Select one or more archives and press **Alt+Shift+F9** (⌥⇧F9), or use the toolbar's **Test** button. Every file in
them is read to the end and checked. The **Archive test** window shows the result, also when nothing is wrong:
"12 files tested: no errors found.", or each damaged entry.

A plain `.tar` stores no checksums, so only its structure can be checked; the result says so.

If none of the selected items is an archive, the app tells you instead of asking anything.
