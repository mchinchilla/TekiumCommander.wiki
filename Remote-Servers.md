**English** · [Español](Servidores-remotos)

# Remote servers (SFTP)

TekiumCommander connects to any server that offers SFTP, which is any server you can reach with `ssh`. A panel on a
server works like a panel on your disk: browse, sort, filter, view files with F3, copy and move in both directions,
create folders and delete.

## Connecting

There are two ways: the **Connections** window, where you keep your servers, or typing an address in the path box.

## Saved connections

Press **Ctrl+F** (**⌘F** on macOS), or click **Connections** on the toolbar (the toolbar is hidden by default; see
[Settings](Settings#toolbar)). The window has two lists and a form:

- **Saved**: your own servers. Choose one to fill the form with it; double-click it, or press Enter, to connect.
- **From ~/.ssh/config**: the hosts of your OpenSSH configuration (see [below](#sshconfig)). Double-click one to connect,
  or choose it and **Save** to keep it in your own list.
- **The form**: **Name**, **Server**, **Port**, **User** and **Folder** (and **Protocol**, when more than one is
  loaded). An empty user is your user name on this computer, an empty port is 22 and an empty folder is `/`.

Buttons: **Connect** opens the server in the active panel and closes the window; **Save** keeps the form under its
name; **New** clears the form; **Delete** removes the selected saved connection; **Close**.

**Passwords are never saved.** There is no field for one, and the user cannot contain `:` or `/`. Connections are
kept in `settings.json` in your [data folder](Installation#where-your-data-is-kept), up to 256 of them.

## Typing an address

Click the path box of a panel, type the server's address and press Enter:

```
sftp://user@host:port/path
```

- `user` is optional: without it, your user name on this computer is used.
- `:port` is optional: without it, port 22 is used.
- `/path` is the folder to open, for example `/home/ana` or `/var/www`.

Examples: `sftp://example.org/srv`, `sftp://ana@example.org/home/ana`, `sftp://ana@192.168.1.20:2222/data`.

**An address never includes a password.** If you type one, the app refuses the address; the password is asked for when
needed. The same addresses work as the target of a copy or move (F5, F6), so you can copy straight to a server.

To come back to your disk, go back in the history with Alt+← (⌥←), or type `file://` followed by the local path, for
example `file:///Users/ana`. A path typed without `file://` while on a server is taken as a path on that server.

## ~/.ssh/config

The app reads your OpenSSH configuration (`~/.ssh/config`, and the files it `Include`s) the same way `ssh` does, and
never writes to it. It is read again each time you open the Connections window, so your edits show up without
restarting.

- **Each concrete `Host` alias is offered** in the Connections window, with its `HostName`, `User` and `Port`. Patterns
  with `*`, `?` or `!` apply to hosts but are not offered themselves.
- **When connecting, its `IdentityFile` lines are used.** Like `ssh`, the keys named there replace the default ones
  (`id_ed25519`, `id_ecdsa`, `id_rsa`), also for an address you type whose host matches a `Host` block.
- **`IdentitiesOnly yes`** makes the ssh-agent offer only the keys those files name. A key that lives only in the
  agent (1Password, Secretive) still works when its `IdentityFile` is the `.pub`.
- **Hosts with `ProxyJump` or `ProxyCommand` are not offered**: the app cannot connect through another server yet.
- If the file cannot be read, the window says so under its heading and connections use the defaults.

Not used: `Match` blocks, `HostKeyAlias` (the key is checked for the real `HostName`) and `CertificateFile`. Typing
`sftp://alias/` in the path box does not resolve the alias; use the Connections window for aliases. A host offered from
the file opens at `/`, not at your home folder.

## The server's key

The first time you connect to a server, the app checks its identity:

- If the server is already in your `~/.ssh/known_hosts` (the file OpenSSH uses), it is trusted without asking.
- Otherwise the **Unknown server** dialog shows its key's fingerprint. Trust it only if it matches the fingerprint the
  server's administrator gave you:
  - **Trust and remember**: trust it now and on later connections;
  - **Trust this time**: trust it for this connection only; you are asked again next time;
  - **Don't connect**.

  Enter and Esc choose **Don't connect**; trusting always takes a click.
- **If a known server presents a different key**, the connection is refused without asking: "The server's key has
  changed since it was trusted. Someone may be in between, so the connection was refused." If the change is expected
  (the server was reinstalled), remove its old line from `~/.ssh/known_hosts`, or from the app's own list described
  below, and connect again.

Keys you accept are saved in the app's own list, in your [data folder](Installation#where-your-data-is-kept), never in
OpenSSH's files.

## Signing in

The app tries, in this order, like OpenSSH:

1. The keys in your **ssh-agent** (macOS and Linux, through `SSH_AUTH_SOCK`). The private keys never leave the agent.
2. Your key files `~/.ssh/id_ed25519`, `~/.ssh/id_ecdsa` and `~/.ssh/id_rsa`, or the `IdentityFile` keys
   [`~/.ssh/config`](#sshconfig) names for that host. If a key has a passphrase, it is asked once.
3. A **password**, asked in a **Sign in** dialog. A wrong password is asked again, up to three times.

Passwords and passphrases are kept only in memory, until you close the app, so a reconnection does not ask again. They
are never written to disk.

## Good to know

- **Many small files** are transferred up to 16 at a time, which makes copies much faster on distant servers.
- **Servers have no trash.** F8 on a server offers to delete permanently instead.
- **Archives on a server** open with Enter like any other archive, and you can pack into or unpack to a server folder.
- **Enter on a file on a server** does not open it in a local application yet. View it with F3, or copy it to your
  disk first.
- **If the connection drops**, the panel says "The connection to the server was lost." A running operation stops at
  that point and its report says so; nothing is left half-written under its real name. The next thing you do
  reconnects.
- **Tabs on servers are remembered.** The visible tab reconnects when the app starts, the others when you show them;
  a password may be asked again then.

## Not supported yet

- Connecting through another server (`ProxyJump`, `ProxyCommand`) and `Match` blocks in `~/.ssh/config`.
- One-time codes and other server questions beyond the password (two-factor sign-in).
- On Windows, the OpenSSH agent's named pipe. The agent is used only if `SSH_AUTH_SOCK` points to a Unix socket; key
  files and passwords work as usual.
- Certificates and hardware security keys (`sk-` keys).
- Other protocols such as FTP, SMB or WebDAV.

## Messages you may see

| Message | Meaning |
|---|---|
| The server cannot be reached. | Wrong host name or port, no network, or a firewall in between |
| The server did not accept the sign-in. | None of your keys or passwords were accepted |
| The server's key was not trusted, so nothing was sent to it. | You chose **Don't connect** |
| The server's key has changed since it was trusted… | See [The server's key](#the-servers-key) |
| No installed module connects to servers of this kind. | The address does not start with `sftp://` |
