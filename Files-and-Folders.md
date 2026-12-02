# Files and Folders

Every file the launcher, the client and a server hosted from the launcher write, where it is, and how to undo the install.

## The launcher itself

`crosscom-launcher.exe` can live in any folder of your own; it doesn't install itself. Keep it out of Program Files, so it can update itself.

| File | What it is |
|---|---|
| `crosscom-launcher.exe` | The launcher, with the client DLLs and the server built into it |
| `crosscom-launcher.exe.old` | The launcher an update replaced, for a moment: deleted the next time the launcher starts |

## The launcher's folder: %APPDATA%\Cross-Com

Paste `%APPDATA%\Cross-Com` into File Explorer's address bar to open it.

| File | What it is |
|---|---|
| `launcher.toml` | The launcher's own choices: the game's folder, DirectX 9 or 11, when logs were last sent, and who can join the server you host |
| `identity.key` | Your [identity](Your-Account-and-Identity), encrypted for your Windows user. Keep it private |
| `identity.ABCD-EFGH.key` | An identity that **Use an identity from another PC** replaced, kept so you can go back (named by its short form) |
| `Saves\` | Cross-Com's saves for the game (see [below](#saves)) |
| `Profile backups\` | Game profiles that **Settings › Saves** replaced or restored over, kept so you can go back |
| `Progress backups\` | What **Bring my progress over** found in the game, kept before it was sent: a folder per attempt, with `progress.json` and a copy of the game's profiles (see [Launcher Settings](Launcher-Settings#progress-from-another-server)) |
| `Server\` | The server you host from the launcher, once you've started it (see [below](#the-hosted-server-server)) |

### Saves

The game keeps one small save through Ubisoft's service: a few settings of its online sessions. On the official servers it went to Ubisoft's cloud; Cross-Com keeps it on this PC instead, one folder per account:

```text
%APPDATA%\Cross-Com\Saves\<account>\<product>-<savegame>.sav
```

Your progression, stats and unlocks aren't in it: the server keeps those. Your options and campaign are in the game's profile ([below](#the-games-profiles)).

### The game's profiles

The game's own profiles are in your Documents folder:

```text
Documents\Ubisoft\Tom Clancy's Ghost Recon Future Soldier\profiles\<account>\<number>\
```

One folder per account you've played with, named after it, and in it one per profile: `profile.dat` (the profile's name), `Settings.ini`, `controls.ini` and the other settings, and `SavedGame` (the campaign). The first time the game finds no profile for an account it asks for a name; Cross-Com gives each new account a profile before the game looks (a copy of the one last played on this PC, or a new one, named after the account), so it doesn't ask. **Settings › Saves** lists them, backs them up, puts them back, and brings in profiles copied from another PC ([Launcher Settings](Launcher-Settings#saves)).

### The hosted server: Server\

Made the first time you press **Start server** on the [Host](Hosting-from-the-Launcher) screen.

| File | What it is |
|---|---|
| `crosscom-server.exe` | The server, put here from the launcher (and replaced when the launcher carries a new one) |
| `crosscom-server.toml` | Its settings, written afresh by the launcher each time the server starts. Changes you make to it by hand don't last |
| `crosscom.db` | Its database: your friends' accounts, their progression and stats |
| `https-certificate.der` | The server's own HTTPS certificate, made at its first start and kept, so its [join codes](Join-Codes) stay the same |
| `https-key.der` | That certificate's private key. Keep it private |
| `server.log` | The server's log, started afresh each time it starts |
| `logs\` | Game logs players sent to your server |
| `news.toml` | Not made by the launcher: put one here to give your server its own news, read at each request so it needs no restart (see [Server Settings](Server-Settings)). Without it, players see a welcome item |

Deleting `https-certificate.der` and `https-key.der` makes the server a new certificate at its next start, and every join code changes. Deleting `crosscom.db` loses every account on your server.

## The game's folder

The folder with `Future Soldier DX11.exe` and `Future Soldier DX9.exe`. **Settings › Logs › Open logs folder** opens its `logs` folder.

| File | What it is |
|---|---|
| `ubiorbitapi_r2_loader.dll` | Cross-Com's client, in place of the game's Orbit library. It points the game at the Cross-Com server, keeps saves on this PC, draws the overlay, keeps the logs and forwards the game's port |
| `uplay_r1_loader.dll` | Cross-Com's client, in place of the game's Uplay library |
| `ubiorbitapi_r2_loader.dll.orig` | The game's own Orbit library, kept so you can [undo the install](#undoing-the-install) |
| `uplay_r1_loader.dll.orig` | The game's own Uplay library, kept the same way |
| `crosscom.toml` | The client's settings (see [below](#crosscomtoml)) |
| `crosscom.log` | The client's log of the current (or last) game. Include it when you [report a problem](Reporting-a-Problem) |
| `logs\crosscom-<yyyymmdd-hhmmss>.log` | Earlier games' logs, named by when (UTC) each game started. The 20 newest are kept |
| `logs\crosscom-<…>.sent.log` | A game's log the server has taken, so it isn't sent again |
| `crosscom-connection.json` | What the client found about your connection during the last game: how your router handles ports, the forward, whether the server reached your game, and when. The Play screen's **Last game** line reads it |

The `.orig` files are made once, the first time the client is installed. A later install, or an update, never overwrites them.

### crosscom.toml

The launcher writes it, and rewrites it whenever you change its settings. Its keys:

| Key | What it is | Set in |
|---|---|---|
| `server` | The Cross-Com server: a host name or an address | Setup, **Settings › Server** |
| `server_certificate` | The server's own HTTPS certificate fingerprint, for a server hosted from a launcher (it comes from the join code). HTTPS to the server then takes that certificate alone | A join code |
| `username` | The account the game signs in with | Setup, **Settings › Server** |
| `password` | A game token (`cct_…`) the launcher got from the server. Players have no password | The launcher |
| `cd_key` | The CD key the game sends with its sign-in | The launcher |
| `log_level` | How much goes into `crosscom.log`: `error`, `warn`, `info` (the default), `debug` or `trace` | By hand |
| `skip_intro_videos` | Skip the intro videos | **Settings › Game** |
| `quick_match_min_players` | The fewest players a Quick Match starts with (2 to 12) | **Settings › Game** |
| `overlay` | The in-game overlay, on (`true`) or off | **Settings › Game** |
| `overlay_key` | The key that opens it, `F1` to `F12` | **Settings › Game** |
| `send_logs` | Send each game's log to the server after it | **Settings › Logs** |
| `port_forwarding` | Ask the router to forward the game's port while it runs | **Settings › Network** |

> [!WARNING]
> `crosscom.toml` holds your game token, which signs the game in to your account on that server. Don't post the file; send `crosscom.log` instead (the token is taken out of logs the launcher sends).

## Undoing the install

**Settings › Game › Restore the game's own files** puts the game's two DLLs back from the `.orig` copies and deletes the copies. Your account and identity stay. To play on Cross-Com again, go to **Play**: the setup shows there.

By hand: close the game, then in the game's folder delete `ubiorbitapi_r2_loader.dll` and `uplay_r1_loader.dll`, and rename the two `.orig` files back to those names (remove `.orig`).

The other files Cross-Com leaves in the game's folder (`crosscom.toml`, `crosscom.log`, `logs\`, `crosscom-connection.json`) do nothing without the client and can be deleted. To remove everything, also delete `%APPDATA%\Cross-Com`, but **copy your identity first** (**Settings › Identity › Copy**) if you might want your accounts back.

## Windows Firewall rules

Not files, but the launcher adds them, in Windows Defender Firewall's inbound rules:

| Rule | For |
|---|---|
| *Ghost Recon Future Soldier (Cross-Com)* | The game's two exes, UDP only, so players in your matches can reach your game |
| *Cross-Com launcher (connection test)* | The launcher, UDP only, so the [connection test](Your-Connection#the-connection-test) can receive the server's packet. The setup adds it; the test asks for it again only when it needs it |
| *Cross-Com server (hosted from the launcher)* | The hosted server: TCP for its web side, UDP for the game's sign-in and services |
