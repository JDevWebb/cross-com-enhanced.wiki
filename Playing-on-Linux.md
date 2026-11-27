Future Soldier is a Windows game, but it runs well on Linux under **Wine** or Steam's **Proton**, and Cross-Com's launcher has a Linux build of its own. The game uses the same Cross-Com client as on Windows: the launcher puts it in the game's folder, and Wine loads it from there.

> The Linux launcher is new and comes with the next release after 0.1.3. Tell us how it goes: [Reporting a Problem](Reporting-a-Problem).

## Get it running

1. Download **`crosscom-launcher-linux-x86_64`** from the [latest release](https://github.com/JDevWebb/cross-com-enhanced/releases/latest) into a folder of your own (it updates itself there), such as `~/Games/Cross-Com`.
2. Make it runnable and start it:
   ```sh
   chmod +x crosscom-launcher-linux-x86_64
   ./crosscom-launcher-linux-x86_64
   ```
3. The setup is the same as on Windows ([Getting Started](Getting-Started)), without the Windows Firewall step: it finds the game, you choose a name, and **Set up** installs the client and makes your account.
4. Press **Play**.

Play the game at least once through Steam, Lutris, Heroic or Wine before you set it up, so that its Wine prefix exists.

## Where it looks for the game

| Installed with | Where the launcher looks |
|---|---|
| **Steam** (Proton) | Every Steam library: `~/.local/share/Steam`, `~/.steam/steam`, the Flatpak's `~/.var/app/com.valvesoftware.Steam/…` and the Snap's, and the libraries Steam lists in `libraryfolders.vdf` |
| **Wine** | `~/.wine` |
| **Lutris** | Its prefixes in `~/Games/` |
| **Heroic** | `~/Games/Heroic/Prefixes/` |
| **Bottles** | `~/.local/share/bottles/bottles/`, and the Flatpak's |

In each Wine prefix it looks where Ubisoft Connect installs the game (`drive_c/Program Files (x86)/Ubisoft/Ubisoft Game Launcher/games/…`) and the other usual places. A game elsewhere: **Choose another folder** in the setup, or **Settings › Game › Change**: choose the folder with `Future Soldier DX11.exe`.

## How it starts the game

- **A Steam copy** starts through Steam (`steam -applaunch <app id>`, or the Flatpak's `flatpak run com.valvesoftware.Steam -applaunch`). Steam runs it in the Proton you chose for it in the game's Properties, with its own prefix (`steamapps/compatdata/<app id>/pfx`). The DirectX choice in **Settings › Game** doesn't apply: Steam starts what its launch options say.
- **Any other copy** starts with `wine "Future Soldier DX11.exe"` (or DX9), in the prefix the game's folder is in: the folder above its `drive_c`. To use another Wine, such as Lutris's own runner or a Proton build's `files/bin/wine`, start the launcher with `CROSSCOM_WINE` set to it:
  ```sh
  CROSSCOM_WINE=~/.local/share/lutris/runners/wine/wine-ge-8-26-x86_64/bin/wine ./crosscom-launcher-linux-x86_64
  ```
  The environment you start the launcher with is the game's too, so `WINEDLLOVERRIDES`, `DXVK_HUD` and the like work as usual. DXVK is recommended: install it in the prefix as you would for any game.

The launcher knows the game is running for as long as the game has its log, `crosscom.log`, open, and sends the game's logs to the server after it ends (if you let it, in **Settings › Logs**).

## What's different from Windows

| | On Linux |
|---|---|
| **Firewall** | No firewall step: Linux desktops don't block a game's incoming connections unless you set that up. If you use `ufw` or `firewalld`, allow the game's UDP port (2346 by default) |
| **Your identity** | Kept in `~/.local/share/Cross-Com/identity.key`, readable only by your user (Windows encrypts it for the Windows user instead) |
| **The launcher's folder** | `~/.local/share/Cross-Com` (or `$XDG_DATA_HOME/Cross-Com`): settings, identity, saves, profile backups and the hosted server |
| **Game profiles** | In the prefix's Documents folder: `drive_c/users/<you>/Documents/Ubisoft/Tom Clancy's Ghost Recon Future Soldier/profiles` (Proton's user is `steamuser`). **Settings › Saves** finds them there |
| **Host** | The server runs on port **8080** (Linux keeps ports below 1024 for root). Join codes carry the port, and the router is still asked to forward public port 80 to it |
| **Folder pickers** | zenity or kdialog, whichever is installed, else your desktop's own (its portal) |

## What it needs

A desktop with X11 or Wayland, and the libraries nearly every desktop has: `libxkbcommon-x11` and fontconfig. It's built on Ubuntu 22.04, so it runs there and on anything newer (Debian 12, Fedora, Arch, SteamOS's desktop mode).

If it says *"Library libxkbcommon-x11.so could not be loaded"*, install it: `sudo apt install libxkbcommon-x11-0` (Debian, Ubuntu), `sudo dnf install libxkbcommon-x11` (Fedora), `sudo pacman -S libxkbcommon-x11` (Arch).

If the window doesn't open (a virtual machine without 3D), start it with `CROSSCOM_RENDERER=software`.

## Troubleshooting

- **"Couldn't start the game: there's no wine here"**: install Wine, or set `CROSSCOM_WINE` to the one your games use. For a Steam copy, Steam must be installed where the launcher can start it (`steam` on your `PATH`, or the Flatpak).
- **"The game's folder isn't in a Wine prefix"** (Settings › Saves): the game's folder isn't inside a prefix's `drive_c`, so the launcher can't tell where the game keeps its profiles. Play the game once from its own prefix, or move it into one.
- **The game starts without Cross-Com** (Ubisoft's sign-in, or no overlay): the game was started from somewhere that replaces its folder's DLLs, or with `WINEDLLOVERRIDES` set to use built-in ones for `ubiorbitapi_r2_loader` or `uplay_r1_loader`. Leave those two out of the overrides.
- Everything else is as on Windows: [Troubleshooting](Troubleshooting).
