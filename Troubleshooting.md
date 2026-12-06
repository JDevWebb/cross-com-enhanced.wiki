# Troubleshooting

Find your problem below. In nearly every case, start with these three:

1. **Look at the Play screen's Status panel** in the launcher: the server, the client, the firewall, port forwarding and your last game. Press the button beside anything that has one (**Allow** for the firewall).
2. **Press Play from the launcher**, not from Steam or Ubisoft Connect, at least once: it puts the client back in the game if it's missing or out of date.
3. **Run the connection test:** **Settings › Network › Test my connection** ([how to read it](Your-Connection)).

Still wrong? [Report it](Reporting-a-Problem) soon after it happens, with the time and your time zone: the server's host can then match your game's log with what the server saw.

The exact wording of a message: [Error Messages](Error-Messages). Problems running a server of your own: [Server Troubleshooting](Server-Troubleshooting).

**Jump to:** [The launcher](#the-launcher) · [Setting up](#setting-up) · [Starting the game](#starting-the-game) · [Signing in](#signing-in) · [Matches and matchmaking](#matches-and-matchmaking) · [Friends' servers and join codes](#friends-servers-and-join-codes) · [Hosting from the launcher](#hosting-from-the-launcher) · [The overlay](#the-overlay) · [Updates](#updates)

---

## The launcher

### Defender removed the launcher

Microsoft Defender removes `crosscom-launcher.exe` as soon as it's downloaded, as `Trojan:Win32/Bearfoos.B!ml`. That's a false positive: the files aren't code-signed yet, and the launcher installs DLLs into a game, as cheats do.

1. Open **Windows Security › Virus & threat protection › Protection history**.
2. Open the entry for `crosscom-launcher.exe` and choose **Actions › Restore**.
3. Add exclusions for the launcher's folder and the game's folder, so it isn't taken again.
4. Check the download is genuine before you run it.

Step by step, with how to check it: [Antivirus Warnings](Antivirus-Warnings).

### The launcher won't start, or vanishes

1. **It vanished after downloading or updating:** your antivirus took it. See [above](#defender-removed-the-launcher).
2. **"Windows protected your PC":** Windows SmartScreen doesn't know the file yet, as it isn't code-signed. Choose **More info › Run anyway**, once you've [checked the download](Antivirus-Warnings#check-your-download-is-genuine).
3. **"The launcher couldn't open its window":** its window needs working graphics drivers. Update your graphics driver. In a virtual machine, turn on 3D acceleration, or start the launcher with the environment variable `CROSSCOM_RENDERER=software`.

### The launcher can't update itself

1. **Keep it in a folder of your own,** such as your Desktop or Documents, not `Program Files`: it replaces its own file when it updates.
2. **The game is running:** the bar says *update once the game has closed*. Quit the game, then press **Update**.
3. **It says the release isn't signed yet:** a release is being published. Try again later.
4. **It says the signature or checksum doesn't match:** nothing was installed. Don't install it by hand: [report it privately](Reporting-a-Problem#security-problems).
5. **Antivirus:** the new file may have been taken as it arrived. See [Antivirus Warnings](Antivirus-Warnings).

More: [Error Messages › Updates](Error-Messages#updates).

---

## Setting up

### The setup can't find the game

The launcher looks where Ubisoft Connect and Steam install it. If your copy is elsewhere:

1. Press **Choose folder**.
2. Pick the folder that has `Future Soldier DX11.exe` in it (and `Future Soldier DX9.exe`), not the one above it.

*That folder doesn't hold the game* means it's the wrong folder: go one level in or out.

### The setup says a DLC pack is missing or incomplete

- **Not installed:** that's only a warning. You can play every base-game map and mode; Quick Match only finds you lobbies your game can load. See [DLC Packs](DLC-Packs).
- **Looks incomplete:** a file in the pack's folder is missing or cut short. Verify the game's files in Ubisoft Connect or Steam, then look again (the Play screen checks each time you press Play).

### The server doesn't answer when I press Check

1. **Check the address.** A host name (`play.example.org`) or an IP address (`192.168.1.20`), as its host gave it to you. A friend's server hosted from their launcher takes its whole [join code](Join-Codes).
2. **Check your internet connection**, and try again in a minute: a server restarting takes a moment.
3. **"didn't answer over HTTPS":** the launcher only signs in to a server set up by name or by a public address over HTTPS. If the server never answers, it has no HTTPS yet: its host can set it up ([Server Settings](Server-Settings)). A server on your own network or VPN without HTTPS: type its IP address instead of its name.
4. **"reaches &lt;another server&gt;, not a Future Soldier server":** that machine also hosts a server for another game. Use this server's own domain.
5. **On the community test network:** it may be down for a moment, for an update. Try again in a few minutes.

### "the signature's time is off: check this PC's clock"

Your identity's signature carries the time, and your PC's clock is out.

1. Windows: **Settings › Time & language › Date & time**.
2. Turn on **Set time automatically**, then press **Sync now**.
3. Press **Check** (or **Set up**) again.

### "that name is taken"

Someone on that server already has that name. Choose another: 1 to 32 letters, digits, `-`, `_` and `.`.

### "this server needs its sign-up code"

The server only lets players make accounts with a code its host gives out. Ask them for it, and type it in **Sign-up code** in the setup.

---

## Starting the game

### The game stops at start with "Entry Point Not Found"

That was launcher 0.1.0's client. Download the [latest release](https://github.com/JDevWebb/cross-com-enhanced/releases) and press **Play**: it puts the fixed client in.

### The game started from Steam or Ubisoft Connect doesn't use Cross-Com

The client lives in the game's folder, so starting from Steam or Ubisoft Connect works too. But verifying or updating the game in Steam or Ubisoft Connect can put the game's own files back.

1. Look at the Play screen's Status panel: **Client** should say **Installed**.
2. If not, press **Play** in the launcher once: it installs the client again before the game starts.

### Play says "couldn't install ... (is the game running?)"

The client's files are in use. Quit the game (check Task Manager for `Future Soldier DX11.exe` or `Future Soldier DX9.exe`), then press **Play** again. If the game isn't running, your antivirus may be blocking the files: [Antivirus Warnings](Antivirus-Warnings).

### The game minimised itself, or went black, the first time I played online

Windows' own firewall prompt took the focus from the fullscreen game. The launcher adds the firewall rules for you so this doesn't happen:

1. Quit the game.
2. On the Play screen, press **Allow** beside **Firewall** (it says *Rules missing*).
3. Answer **Yes** when Windows asks whether to let Windows PowerShell make changes: that's the launcher adding the rules, for incoming UDP only.

### I want the game in a window

It can't be: the game runs fullscreen only, and writes its fullscreen setting back each time it starts.

### The game is slow or doesn't start on an old graphics card

Try **Settings › Game › Renderer › DirectX 9**, then **Play**. DirectX 11 is better on anything recent.

---

## Signing in

### The overlay says "No server is set" or "No account is set in crosscom.toml"

The client is in the game, but the launcher's setup didn't finish. Quit the game, open the launcher and finish the setup.

### The game says "Connection to server lost", or the overlay says "Server unreachable"

The server stopped answering. Usually it's restarting for an update, and it's back within a minute or two.

1. Look at the launcher's Play screen: does the server show as **Online**?
2. Check your own internet connection.
3. If it lasts on the community test network, see whether others are having the same problem in [Discussions](https://github.com/JDevWebb/cross-com-enhanced/discussions), and [report it](Reporting-a-Problem) with the time.

### I moved to a new PC and my account is gone

Your account belongs to your [identity](Your-Account-and-Identity), which stays on the PC that made it. On the old PC, **Settings › Identity › Copy**; on the new one, paste it into **Use an identity from another PC** and press **Use**. Copying `identity.key` as a file doesn't work: it's encrypted for your Windows user.

Lost the old PC with no copy kept? Then the account can't be signed in to again. Make a new one.

### My account or stats were reset

The community test network may be reset between test builds. Make your account again in the setup (**Settings › About › Run the setup again**).

---

## Matches and matchmaking

### Quick Match finds nobody

1. **It only finds players on the same server.** On the community test network that's everyone testing; the Play screen shows how many are online. Quiet hours are quiet: arrange a time with friends.
2. **DLC packs:** Quick Match leaves out lobbies that use a pack you don't have. Missing packs mean fewer matches: the Play screen says which you're missing ([DLC Packs](DLC-Packs)).
3. **A Strict connection, on a server without the relay** (older than 0.1.4): Quick Match only sends you to hosts anyone can reach, which can be few. Run **Settings › Network › Test my connection**; if it says Strict, turn on UPnP in your router ([Port Forwarding and Routers](Port-Forwarding-and-Routers)).
4. **Each mode is its own search:** someone hosting Conflict isn't found by a Saboteur search.
5. **For a game with a friend,** invite them from the lobby instead.

### A match never starts in the lobby

A Quick Match starts when enough players are in: 2 by default. **Settings › Game › Fewest players to start a match** sets it (2 to 12), and the lobby's host can change it for that lobby in the overlay's **Lobby** tab (<kbd>F5</kbd>), before the match starts. Squad matches take half that a side. Custom matches, Guerrilla and co-op start when their host launches them.

### A friend can't join my match

Matches are hosted by players, so your friend's game connects to yours.

1. **Same server?** You must both be signed in to the same server. Compare the server on both launchers' Play screens.
2. **Same DLC?** A match that uses a pack needs every player to have it. Your friend may see *"The host is using content that you have not yet downloaded"*.
3. **Same launcher version?** Both press **Check for updates** in **Settings › About**.
4. **Windows Firewall:** on the Play screen, **Firewall** should say **Game allowed**. If it says *Rules missing*, press **Allow**.
5. **"Failed to join friend. Unable to establish connection to host", or the party breaks up as the match starts:** your games can't reach each other directly (Cloudflare's WARP, a mobile network). Both go back to the main menu, open Multiplayer again, and try once more: the server then [relays](Your-Connection#the-relay) your match.
6. **Your connection:** run **Settings › Network › Test my connection** on the host's PC. *Open* is best. *Moderate*: players behind strict routers may not reach you directly. *Strict*: few players can; turn on UPnP in your router.
7. **Port forwarding on?** **Settings › Network › Ask my router to forward the game's port** should be on, and UPnP on in your router.
8. **Carrier-grade NAT:** if the test says your internet provider or another router is in front of yours, port forwarding can't help; the relay (point 5) still can. Or let a friend with a better connection host, or ask your provider for a public address. See [Your Connection](Your-Connection).
9. **Other firewall software** (a security suite, say) may block the game's UDP traffic: allow `Future Soldier DX11.exe` and `Future Soldier DX9.exe` in it.
10. **Try the other way round:** let your friend host.

Still failing? Both of you send your logs (**Settings › Logs › Send now**) and [open a connection issue](Reporting-a-Problem) with the time.

### "Joining Session" never ends, or a join fails

Go through [A friend can't join my match](#a-friend-cant-join-my-match) on the **host's** PC. If it happens with every host, run the connection test on your own PC too: a *Blocked* result means a firewall or the network you're on is stopping the game's traffic. A join that fails once can work the second time: go back to the main menu, open Multiplayer again and retry, and the server [relays](Your-Connection#the-relay) your games if they couldn't reach each other.

### Join Game can't be selected when I open Multiplayer

The first time the Multiplayer screen opens after the game starts, the arrow keys and the mouse can skip **Join Game**. Press **Back** to the main menu and open **Multiplayer** again: it's selectable the second time. It's a quirk of the game that we haven't tracked down; nothing is wrong with your connection or server.

### Players can't reach me, though my router has UPnP

1. Run **Settings › Network › Test my connection** and read its details.
2. *The router agreed, but nothing came in through it*: answer **Yes** when Windows asks to let the launcher's test in, or there's a second router in front of yours (one from your provider, say).
3. *Your router's internet address isn't the one the server sees*: a second router, your provider's NAT or a VPN is in the way. Turn the VPN off while you play.

See [Your Connection](Your-Connection) and [Port Forwarding and Routers](Port-Forwarding-and-Routers).

### Voice chat doesn't work

Voice chat hasn't been tested yet: it needs real microphones. Please [report](Reporting-a-Problem) what you find.

---

## Friends' servers and join codes

### I can't join my friend's server with their join code

A join code looks like `203.0.113.7#9a3f…` (64 letters and digits after the `#`), sometimes with a port: `203.0.113.7:8080#9a3f…`.

1. **Paste the whole code** into **Settings › Server › Another server** (or the setup's server step), then press **Check**. *That join code isn't whole* means it was cut short: ask for it again (your friend presses **Copy** by it on their **Host** screen).
2. **Use the right code.** Your friend's Host screen shows one for each place:
   - **Friends on the internet**: you aren't on their network.
   - **Friends on your network**: you're on the same home network.
   - **Friends on your VPN (Tailscale)**: you're on the same VPN.
   A network code from someone else's house won't work. There's no internet code if your friend chose **My network and VPN** only: they'd need to stop the server, choose **Anyone on the internet with a join code**, and start it again.
3. **Their server must be running.** It runs only while their launcher is open, and stops when they close it. Their Host screen should say **Running**.
4. **Their server must be reachable.** On their Host screen, under **Reaching it**, **From outside** should say **Reachable**. If it says *Not reachable*, or a port is *Not forwarded*, they need to fix that first: [Hosting from the Launcher](Hosting-from-the-Launcher), [Port Forwarding and Routers](Port-Forwarding-and-Routers).
5. **"its host's join code may have changed"** or **"not the certificate the join code names"**: their server isn't the one the code was made for any more (it was set up afresh, or their internet address changed). Ask for their current code.
6. **Your name is taken there:** choose another one for their server.

Once it answers, **Switch to this server** makes your game play there, with an account of its own. To go back, pick the community test network (or your usual server) again in **Settings › Server**.

### My friend and I are on the same server but can't find each other's matches

Check that the host's own game plays on their server: their Host screen's **Your game** card should say *on this server*. If not, they press **Play on my server**. Then follow [A friend can't join my match](#a-friend-cant-join-my-match).

---

## Hosting from the launcher

The common problems in short; more in [Hosting from the Launcher](Hosting-from-the-Launcher) and [Server Troubleshooting](Server-Troubleshooting).

### Start server fails with "didn't answer on port 80" or "a port it needs ... is in use"

Another program has TCP port 80, or UDP 21030 or 21031: a web server, another Cross-Com server, some chat or remote-desktop tools. Close it, then **Start server** again.

### Windows Firewall says "Not allowed"

You answered **No** when Windows asked. **Stop server**, then **Start server**, and answer **Yes**.

### The router won't forward the ports

1. Turn on UPnP in your router's settings (often under *Advanced* or *NAT*), then **Stop server** and **Start server**. The launcher makes the *Friends on the internet* code from the web port forward your router gives it, so without UPnP (or PCP or NAT-PMP) there's no internet code.
2. **A UDP port says *Another port*:** the router forwarded a different number. Forward UDP 21030 and 21031 to this PC by hand in the router. See [Port Forwarding and Routers](Port-Forwarding-and-Routers).
3. **Carrier-grade NAT** (*Your internet provider or another router is in front of yours*): friends on the internet can't reach a server at your place. Choose **My network and VPN** and play together over a VPN such as Tailscale, or let a friend with a public address host.

### Defender removed crosscom-server.exe

The launcher writes the server to `%APPDATA%\Cross-Com\Server`, and antivirus programs may flag it as they flag the launcher. Restore it and exclude that folder: [Antivirus Warnings](Antivirus-Warnings#the-hosted-server).

---

## The overlay

### The overlay doesn't open

1. **Wait a moment:** the overlay starts about 10 seconds after the game. A note in the top-right corner, *Cross-Com: F5 opens the overlay*, says it's ready.
2. **On a laptop:** the top row may control brightness or volume. Press <kbd>Fn</kbd>+<kbd>F5</kbd>, or turn on Fn Lock.
3. **Choose another key:** **Settings › Game › Overlay key** (F1 to F12), then restart the game.
4. **Is it on?** **Settings › Game › In-game overlay** must be on.
5. **No note at all, whatever the key:** the overlay couldn't start, and `crosscom.log` in the game's folder says why (for example *DirectX 11 wouldn't make the device the overlay hooks through*). Try **Settings › Game › Renderer › DirectX 9**, update your graphics driver, and [report it](Reporting-a-Problem) with the log.

### The game doesn't react to the mouse or keyboard

The overlay is open: while it is, the game gets no mouse or keyboard. Press <kbd>F5</kbd> (or your key) or <kbd>Esc</kbd> to close it.

### The overlay says Moderate or Strict

Some players, or most, can't join the matches you host. Turn on UPnP in your router, and check **Settings › Network › Ask my router to forward the game's port** is on. See [Your Connection](Your-Connection).

### I can't change a lobby's most players

A lobby's size is fixed when it's made. The overlay's **Most players** applies to the lobbies you make next: leave and make the lobby again.

---

## Updates

### The launcher doesn't offer the new version

1. **Settings › About › Check for updates** looks straight away.
2. *This is a development build: it doesn't update itself*: get a release from the [releases page](https://github.com/JDevWebb/cross-com-enhanced/releases).
3. *Couldn't look for a newer launcher*: GitHub couldn't be reached. Check your connection.

---

## Still stuck?

- [Error Messages](Error-Messages): look up the exact message.
- [FAQ](FAQ): quick answers.
- [Reporting a Problem](Reporting-a-Problem): send your logs and open an issue.
- [Discussions](https://github.com/JDevWebb/cross-com-enhanced/discussions/categories/help): ask other players.
