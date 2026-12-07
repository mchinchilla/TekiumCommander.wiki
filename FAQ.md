**English** · [Español](Preguntas-frecuentes)

# FAQ and troubleshooting

## Installing and starting

**macOS says the app cannot be opened, or that it cannot be verified.**
The app is not notarized by Apple yet. Allow it once from **System Settings › Privacy & Security › Open Anyway**, as
described in [Installation](Installation#the-first-time-you-open-it). If macOS says the app "is damaged", the
`xattr -dr com.apple.quarantine` command shown there fixes it.

**Windows says "Windows protected your PC".**
The installer is not code-signed yet. Click **More info**, then **Run anyway**.

**The AppImage does not start when I double-click it.**
Make it executable first: `chmod +x TekiumCommander-*.AppImage`, or tick "Allow executing file as program" in your file
manager's properties.

## Keyboard

**The function keys change the volume or brightness instead (Mac and some laptops).**
Hold **Fn** while pressing them, or make them standard function keys: on macOS in **System Settings › Keyboard**
("Use F1, F2, etc. keys as standard function keys"); on laptops, usually with Fn+Esc or a setting in the firmware.

**Alt+F5, Alt+F9 or Alt+Shift+F9 do nothing on Linux.**
Some desktops keep Alt+function keys for themselves. Turn on the toolbar (right-click the top strip › **Show the
toolbar**) and use **Pack**, **Unpack** and **Test**, or change the desktop's shortcut.

**My Mac keyboard has no Insert key.**
Use Shift+↓/Shift+↑ or Space to select entries.

**Where is the Alt key on a Mac?**
It is the ⌥ Option key. Ctrl shortcuts use ⌘ on macOS, except Ctrl+Tab for tabs.

**Typing a letter jumps somewhere instead of doing a shortcut.**
That is type-to-find: letters typed on the list jump to a matching name. Shortcuts with Ctrl, ⌘, Alt or function keys
are not affected. Press Esc to stop a search.

## Files and folders

**A file I created in another program does not appear.**
On your disk it appears by itself within a fraction of a second; while an operation runs or a question is open, it
appears when they end. Inside an archive, on an SFTP server or on a network drive nothing tells the panel: press
Ctrl+R (⌘R) to read the folder again.

**F8 on Windows asks to delete permanently.**
The Windows Recycle Bin is not supported yet, so the app offers permanent deletion instead and asks for confirmation.
Permanent deletion cannot be undone.

**Enter on a file does nothing, or shows an error.**
Enter opens a file on your disk in the application your system uses for it. If there is none, a message says so. Files
inside archives and on servers cannot be opened in another application yet: view them with F3, or copy them to your
disk.

**How do I rename a file?**
There is no rename command yet.

**How do I search for files in subfolders?**
There is no search across folders yet. In the current folder, type the start of a name to jump to it, or use the
**Filter** box.

**F4 Edit is greyed out.**
There is no built-in editor. Press Enter to open a file in its usual application, or F3 to view it.

**Undo says something could not be undone.**
Overwritten files and permanently deleted files cannot be restored, and entries changed after the operation are left
alone. See [File operations](File-Operations#undo).

## Archives and viewers

**An archive does not open.**
Encrypted archives and multi-volume RAR archives are not supported. A damaged archive says so. Archive support loads
just after the window appears, so in the first instant after starting the app an archive is not recognized yet.

**F3 says no viewer can show the file.**
The format is not one of those listed in [Viewers](Viewers). Password-protected PDF, Word, Excel and PowerPoint files,
and the old `.doc`, `.xls` and `.ppt` formats, cannot be opened either.

## Servers

**"The server's key has changed since it was trusted."**
The server presented a different key from the one you trusted. This can mean someone is intercepting the connection.
If you know the server was reinstalled or its key changed, remove its old entry from `~/.ssh/known_hosts` (or from the
app's own list in the data folder) and connect again.

**My `~/.ssh/config` host alias does not work.**
`~/.ssh/config` is not read yet. Type the full address: `sftp://user@host:port/path`.

**The server asks for a one-time code.**
Two-factor sign-in is not supported yet; only keys and passwords are.

## Updates

**Settings says "This copy was not installed with the package, so it cannot update itself."**
You are running a copy that was not installed from a release package, for example one built from source. Download a
release to get automatic updates.

**Settings says "No address to look for updates at has been set."**
This copy was built without an update address, which happens with copies built by hand. Release downloads have one.

**Could not look for updates.**
The reason follows the message (no network, for example). The app tries again the next time it starts, or when you
click **Check now**.

## Settings and language

**How do I go back to the default settings?**
Close the app and delete `settings.json` from your [data folder](Installation#where-your-data-is-kept). This also
forgets the tabs and the window position.

**The window does not become translucent.**
Your system did not allow it (on Linux this needs a compositor); Settings says so under **Window**.

**I added a `.po` file but the language is not in the list.**
Restart the app: the list is read at startup. Check that the file is in the `lang` folder of your data folder, that its
name is a language code (`fr.po`, `pt-BR.po`) and that it ends in `.po`.

## Closing

**Closing the app asks about an operation in progress.**
A copy, move or delete is still running. **Cancel and quit** stops it cleanly (nothing is left half-written) and
closes. Otherwise the operation continues.
