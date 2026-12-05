**English** · [Español](Instalacion)

# Installation

Every release is published on the [Releases page](https://github.com/mchinchilla/TekiumCommander/releases/latest).
Releases are built automatically from the source when a new version is tagged, for all three systems at once.

## Which file to download

| System | File | Notes |
|---|---|---|
| macOS (any Mac) | Universal installer, `.pkg` | Installs the Apple Silicon or the Intel build, whichever your Mac needs |
| macOS (Apple Silicon) | `.zip` with the app | Unzip and drag `TekiumCommander.app` wherever you like |
| macOS (Apple Silicon) | `.pkg` installer | Installs into `/Applications` |
| Windows x64 or Arm64 | `Setup.exe` | Installs for your user only, no administrator rights needed |
| Windows x64 or Arm64 | Portable `.zip` | Unzip anywhere and run `TekiumCommander.exe` |
| Linux x64 or arm64 | `.AppImage` | One file: make it executable and run it |

Pick the file that matches your processor: **x64** for Intel and AMD, **arm64** for Apple Silicon, Snapdragon and
other ARM machines.

## macOS

Requires macOS 14 (Sonoma) or later.

**With the installer (`.pkg`):** open it and follow the steps. It installs TekiumCommander into `/Applications` and
opens it when it finishes.

**With the `.zip`:** unzip it and move `TekiumCommander.app` to `/Applications` or any folder of yours. A copy in a
folder you own can update itself without asking for an administrator password.

### The first time you open it

The app is signed ad hoc, not with an Apple Developer ID, and it is not notarized. macOS therefore blocks it the first
time, both the app from the `.zip` and the `.pkg` installer. To allow it once:

1. Open it. macOS warns that it cannot verify the app and does not open it: close that message.
2. Go to **System Settings › Privacy & Security**, scroll down to the message about TekiumCommander and click
   **Open Anyway**. Confirm with your password if asked.

On macOS 14 you can also Control-click (or right-click) the app in the Finder and choose **Open**.

If you prefer the Terminal, removing the quarantine flag does the same:

```bash
xattr -dr com.apple.quarantine /Applications/TekiumCommander.app
```

After that, the app opens normally, and updates it downloads itself are not blocked again.

## Windows

**With `Setup.exe`:** run it. The app is installed for your user in `%LocalAppData%\TekiumCommander`, without
administrator rights.

**Portable:** unzip the `.zip` anywhere (a USB drive works too) and run `TekiumCommander.exe` from that folder.

The installer and the program are not code-signed yet, so Windows SmartScreen may say "Windows protected your PC".
Click **More info** and then **Run anyway**.

## Linux

Download the `.AppImage` for your architecture, make it executable and run it:

```bash
chmod +x TekiumCommander-*.AppImage
./TekiumCommander-*.AppImage
```

An AppImage is not installed, so it does not add itself to your application menu. Tools such as AppImageLauncher or
Gear Lever can do that for you.

The app draws its window through X11; on a Wayland desktop it runs through XWayland.

## Starting in a folder

You can pass a folder when starting the app, for example from a terminal:

```bash
TekiumCommander ~/Projects
```

That folder opens in the left panel. Without one, the app reopens the tabs you had when you last closed it.

## Updates

Installed copies update themselves from GitHub Releases:

- Once a day at most, after the window is open, the app looks for a newer release and downloads it in the background.
- When it is ready, a strip at the bottom of the window says **Version X is ready to install.** Click **Restart now**,
  or simply keep working: the update is installed when you close TekiumCommander.
- **Restart now** waits while a copy, move or delete is running, so no operation is cut in half.
- You can turn the daily check off, or check right away, in [Settings](Settings) › **Updates**.

The AppImage and the app from the macOS `.zip` update themselves too, as long as the file or folder they are in can be
written by your user. A copy installed for all users (the `.pkg` into `/Applications`) may need an administrator
password to update.

A copy that was not installed from a release package (for example one built from source with `dotnet run`) cannot
update itself, and Settings says so.

## Where your data is kept

Your settings, remembered tabs and window position, accepted server keys, and any languages or plugins you add yourself
live in a folder of your own, separate from the program. Updating or uninstalling the app does not touch it.

| System | Folder |
|---|---|
| macOS | `~/Library/Application Support/TekiumCommander` |
| Windows | `%APPDATA%\TekiumCommander` |
| Linux | `$XDG_DATA_HOME/TekiumCommander`, by default `~/.local/share/TekiumCommander` |

The settings themselves are in `settings.json` in that folder.

## Uninstalling

- **macOS:** move `TekiumCommander.app` to the Trash.
- **Windows:** uninstall it from **Settings › Apps** (installer), or delete its folder (portable).
- **Linux:** delete the AppImage.

To remove your settings as well, delete the data folder listed above.
