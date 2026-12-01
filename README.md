# RDP Launcher

<img src="desktop/icon/rdp-launcher-256.png" width="96" align="right" alt="RDP Launcher icon">

A small remote desktop launcher for macOS and Linux. Pick a saved computer, or type a new address, and it opens an RDP session with [FreeRDP](https://www.freerdp.com/). It remembers your connections and keeps passwords in the system keychain.

It's a few hundred lines of portable C (C11 + POSIX), linking only against libc. Everything platform-specific is done by calling programs the OS already has.

> **Status:** 0.0.x, in development. Works day to day on macOS (Apple Silicon) and Ubuntu (x86_64); also builds and connects on Raspberry Pi OS (arm64).

## Why this exists

I needed remote access to a new Ubuntu desktop, and the ready-made apps I downloaded didn't work with it:

- **Microsoft Windows App** reached GNOME's own remote desktop but stayed on a black screen. It doesn't complete the reconnect step that GNOME's headless Remote Login uses.
- **FreeRDP** worked, but only as a long terminal command that asks for the password every time.

RDP Launcher is the missing piece: FreeRDP's compatibility with a simple app around it.

It was built with the help of **Claude** (Anthropic's AI assistant): design, C code, testing on macOS and Linux, and these docs, working alongside me.

## Features

- **Saved connections.** Recently used ones are listed first. Connect by double-click, the Connect button or Return.
- **New connection.** Type `mypc.local`, `192.168.1.20` or `192.168.1.20:3390`. Username and password go in one box, and you can save the password.
- **`.rdp` files.** Opens standard Remote Desktop files, UTF-8 or Windows' UTF-16. Their screen and display settings are kept. Their sharing settings (drives, printers…) are not: see [Security](#security).
- **Several addresses per computer.** For example a `.local` name plus an IP, or a VPN name. The first one that answers is used.
- **Passwords never touch the command line.** They're read from the macOS Keychain or the freedesktop Secret Service (GNOME Keyring / KWallet) and passed to FreeRDP through a pipe.
- **Clear errors.** A failed connection shows FreeRDP's actual reason. Closing a session normally shows nothing.
- **Works from a terminal too:** `rdp-launcher mypc`, `rdp-launcher list`, `rdp-launcher open file.rdp`.

## Requirements

| | macOS | Ubuntu / Debian | Fedora |
|---|---|---|---|
| build | Xcode Command Line Tools | `build-essential` | `gcc make` |
| RDP client | `brew install freerdp` | `freerdp3-sdl` | `freerdp` |
| password store | built in (Keychain) | `libsecret-tools` | `libsecret` |
| dialogs | built in | `zenity` | `zenity` (or `kdialog`) |

`rdp-launcher doctor` reports what a machine is missing.

## Install

```bash
make
make check            # self-test, no network or GUI needed
make install          # → ~/.local/bin/rdp-launcher and its man page
make install-desktop  # the clickable app: ~/Applications/RDP Launcher.app on macOS,
                      # an app-grid entry + .rdp file association on Linux
```

`make install PREFIX=/usr/local` installs system-wide. `DESTDIR`, `CC`, `CFLAGS` and `LDFLAGS` are respected. `make uninstall` and `make uninstall-desktop` remove everything.

## Use

Open **RDP Launcher**. The window lists your saved computers, with buttons:

- **Connect:** connects to the selected computer (or double-click it). Only what isn't saved yet is asked for.
- **New…:** opens a new connection by address. It's saved to the list afterwards.
- **Open .rdp…:** opens a Remote Desktop file. On Linux you can also double-click `.rdp` files.
- **Remove…:** deletes the selected connection and its saved password.

The same from a terminal:

```bash
rdp-launcher list                  # saved computers, and which answer right now
rdp-launcher mypc                  # connect
rdp-launcher new                   # the New… dialog
rdp-launcher open work.rdp         # connect using an .rdp file (or: rdp-launcher work.rdp)
rdp-launcher test mypc             # check each address, without logging in
rdp-launcher add mypc              # create a saved computer by hand ($EDITOR)
rdp-launcher set-password mypc     # store / replace the password
rdp-launcher forget-password mypc
rdp-launcher remove mypc
```

See `man rdp-launcher` for details and exit codes.

## Saved computers

Each one is a small text file in `~/.config/rdp-launcher/hosts/<name>.conf` (or under `$XDG_CONFIG_HOME`). The app writes them for you, and they're safe to edit:

```ini
name      = My PC
addresses = mypc.local 192.168.1.20    # tried in order; the first that answers wins
port      = 3389
user      = me
client    = freerdp                    # or windows-app (macOS only)
args      = /dynamic-resolution        # extra FreeRDP options, e.g. /drive:docs,/home/me/Documents to share a folder
rdpfile   = /path/to/mypc.rdp          # optional: FreeRDP also loads its settings
env       = SDL_RENDER_VSYNC=1         # optional: NAME=value added to FreeRDP's environment
```

Logs live in `~/.local/state/rdp-launcher/`: `rdp-launcher.log` (timestamped events, never passwords) and one FreeRDP log per computer.

## Security

What RDP Launcher does:

- **Passwords** are kept in the system password store and reach FreeRDP through a pipe. They never appear on a command line, in the environment, in a log or in RDP Launcher's own files.
- **`.rdp` files can't share your computer.** An `.rdp` file can ask to share your drives, printers, cameras and other devices with the remote computer. A file from someone else could use that to read your files. RDP Launcher gives FreeRDP a copy of the file without those settings, and the first time you open a file from the app it asks before connecting, showing the address the file leads to. To share something on purpose, add the FreeRDP option to `args` in the saved computer's file, e.g. `/drive:docs,/home/me/Documents`.
- **The connection** is encrypted by FreeRDP (TLS). The remote computer's certificate is trusted on the first connection and checked after that.

What to keep in mind:

- **Only open `.rdp` files you trust.** The file still chooses which computer you connect to, and the clipboard is shared during a session, as in any RDP client.
- **Make the first connection to a computer on a network you trust.** Someone who answers in its place that first time could see your password.
- **Saved passwords are as safe as your user account.** Any program running as you can ask the password store for them. If your computer logs in without a password and the keyring has an empty password, they're stored unencrypted.
- RDP Launcher is a small personal project. Nobody has audited it.

## Setting up an Ubuntu (GNOME) computer to connect to

Do this once on the computer you want to reach. GNOME's built-in **Remote Login** works headless: no monitor, nobody logged in.

1. Settings → System → Remote Desktop → **Remote Login** → on.
2. `sudo grdctl --system rdp set-credentials`. The toggle alone leaves the login empty, and connections are refused with `Credentials are not set`.
3. Its address is `<hostname>.local` on most home networks.

You'll be asked twice: first for the Remote Login credentials, then for your normal user on the GNOME login screen. Use `client = freerdp` (the default). Microsoft's Windows App doesn't complete GNOME's reconnect step and shows a black screen.

## Platform notes

**macOS**
- **Display-driver crash on macOS 15: fixed in 0.0.8.** Up to 0.0.7, sessions could restart one Mac (M3 Max, macOS 15.8.1, external 4K display at 240 Hz) with a kernel panic in Apple's display driver: `"mismatched swapID's" @UnifiedPipeline.cpp`. FreeRDP was handing frames to the screen out of step with its refresh. RDP Launcher now starts FreeRDP with `SDL_RENDER_VSYNC=1`, and the same Mac on the same display no longer crashes. If you ever see that panic with 0.0.8 or later, add `env = SDL_RENDER_DRIVER=opengl` to the saved computer's file and please open an issue.
- The app asks once for **Local Network** permission ("find devices on your local network"). It keeps retrying for 15 s while the prompt is up. The app stays running during a session, because macOS ties the permission to the running app.
- Rebuilding the app may make macOS ask again.
- `.rdp` files open through the app's **Open .rdp…** button. Finder double-click isn't supported, because Finder delivers files through Apple Events, which a plain C program doesn't receive.

**Linux**
- `make install-desktop` registers an `application/x-rdp` type (Ubuntu otherwise treats `.rdp` as text) and makes RDP Launcher its default app.
- Saving passwords needs an unlocked keyring, which a normal desktop session has. If the computer logs in automatically, there's no login password to unlock it with: the keyring asks for its own password once after each start. From a login with no display (SSH), RDP Launcher waits 8 s for a locked keyring, then carries on without the saved password.

## How it works

`rdp-launcher` finds a FreeRDP binary (`sdl-freerdp3`, `sdl-freerdp`, `xfreerdp3` or `xfreerdp`). It checks the saved addresses with a short non-blocking connect, then starts FreeRDP with every option, including the password, written into a pipe (`/args-from:fd:N`). Nothing sensitive appears in `ps` or the environment. The dialogs are `osascript` (AppleScript, plus JavaScript with the Cocoa bridge for the custom windows) on macOS, and `zenity` or `kdialog` on Linux. All OS-specific code is in `src/platform.c`.

## License

[MIT](LICENSE).

RDP Launcher runs FreeRDP but contains none of its code. FreeRDP is a separate project under the Apache License 2.0. RDP Launcher isn't affiliated with or endorsed by the FreeRDP project.
