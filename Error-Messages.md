# Error Messages

What the launcher, the overlay and the game say, what it means, and what to do. Use your browser's find (<kbd>Ctrl</kbd>+<kbd>F</kbd>) with a few words of your message. Parts in *&lt;angle brackets&gt;* change: a server's address, a version, a reason passed on from Windows or the network.

Many messages end with a reason in brackets, such as *(connection refused)* or *(timed out)*. That's Windows' or the network's own words for what went wrong: include it when you [report a problem](Reporting-a-Problem).

Not sure which problem you have? Start at [Troubleshooting](Troubleshooting).

**Jump to:** [Setup and the server](#setup-and-the-server) · [Signing in and accounts](#signing-in-and-accounts) · [Join codes and hosted servers](#join-codes-and-hosted-servers) · [The game and the client](#the-game-and-the-client) · [Updates](#updates) · [Connection and port forwarding](#connection-and-port-forwarding) · [Logs](#logs)

---

## Setup and the server

These show in the setup (the first launch, or **Settings › About › Run the setup again**), when you press **Check** on a server, in **Settings › Server**, and in the bar at the bottom of the launcher.

### The game's folder

| Message | What it means | What to do |
|---|---|---|
| *Choose the game's folder.* | The setup couldn't find the game where Ubisoft Connect or Steam install it | Press **Choose folder** and pick the folder with `Future Soldier DX11.exe` in it |
| *That folder doesn't hold the game: choose the one with "Future Soldier DX11.exe" in it.* | The folder you picked isn't the game's | Pick the folder that has `Future Soldier DX11.exe` (and `Future Soldier DX9.exe`) in it, not a folder above or below it |
| *That folder doesn't hold the game.* | The same, when the setup finishes | As above |
| *This launcher was built without the client; download a release.* | You have a development build without the client inside | Download `crosscom-launcher.exe` from the [releases](https://github.com/JDevWebb/cross-com-enhanced/releases) |
| *couldn't install &lt;dll&gt;: &lt;reason&gt; (is the game running?)* | The launcher couldn't put its client into the game | Quit the game and try again. If the game isn't running, your antivirus may be blocking the file: see [Antivirus Warnings](Antivirus-Warnings) |
| *couldn't keep the game's &lt;dll&gt;: &lt;reason&gt;* | It couldn't make the backup of the game's own file it keeps before installing | Check the game's folder isn't read-only, and that you have space on the drive. |
| *couldn't restore &lt;dll&gt;: &lt;reason&gt; (is the game running?)* | **Restore the game's own files** couldn't put a file back | Quit the game, then try again |
| *couldn't write crosscom.toml: &lt;reason&gt;* | The client's settings file in the game's folder couldn't be written | Quit the game and try again; check your antivirus isn't blocking the folder |
| *couldn't save the launcher's settings: &lt;reason&gt;* | Its own settings in `%APPDATA%\Cross-Com` couldn't be written | Check the folder isn't read-only or blocked by your antivirus. See [Files and Folders](Files-and-Folders) |

### The DLC packs

| Message | What it means | What to do |
|---|---|---|
| *Not installed: &lt;packs&gt;. You can play everything else online, but not &lt;modes and maps&gt;: a match that uses it needs every player in it to have it.* | A DLC pack isn't in the game's `DLC` folder | Nothing, if you don't have it: the game still starts, and Quick Match only finds you lobbies your game can load. To play those maps and modes, install the pack. See [DLC Packs](DLC-Packs) |
| *&lt;pack&gt; looks incomplete (DLC\dlc1\dlc1.big is missing), so the game won't load it. Check the game's files in Ubisoft Connect or Steam.* (or *is only &lt;n&gt; bytes*, or *dlc.ini is missing*) | The pack's folder is there, but a file in it is missing or cut short | Verify the game's files in Ubisoft Connect or Steam |

### Checking the server

| Message | What it means | What to do |
|---|---|---|
| *Enter the server's address.* | **Another server** is picked, with no address | Type the address (`play.example.org`, `192.168.1.20`) or paste a [join code](Join-Codes), then **Check** |
| *Couldn't look up &lt;server&gt; (&lt;reason&gt;). Check the address is right, or try again in a moment: your internet connection or its DNS may be down.* | That name wasn't found | Check the spelling. If it's right, check your internet connection and try again |
| *couldn't reach &lt;server&gt;: &lt;reason&gt;* | Nothing answered on the server's port 80, where the game asks for its online config | The server may be down or restarting: try again in a few minutes. For a friend's server, see [Join codes and hosted servers](#join-codes-and-hosted-servers) |
| *&lt;server&gt; answered &lt;status&gt;: is it a Cross-Com server?* | Something answered, but not as a Cross-Com server (a web site, a router's page) | Check the address. Ask whoever runs it which address to use |
| *&lt;server&gt; didn't say where to sign in: is it a Cross-Com server?* | The same: its answer wasn't the game's online config | As above |
| *&lt;server&gt; reaches &lt;another server&gt;, not a Future Soldier server. The machine may host both: set this server up by its own domain.* | That machine also hosts a server for another game, and the address you typed reaches that one | Use this server's own domain name. Ask its host which one |
| *&lt;server&gt; didn't answer over HTTPS (&lt;reason&gt;). It may be down for now; try again in a moment. If it never answers, it may not have HTTPS: the launcher only signs in to a server set up by name or on the internet encrypted, so it needs HTTPS; whoever runs it can set it up: &lt;link&gt;. A server on your own network or VPN without HTTPS can be set up by its IP address.* | The launcher only signs in over HTTPS to a server set up by a name or a public address | Try again in a moment. If it never works, the server has no HTTPS yet: its host can set it up ([Server Settings](Server-Settings)). A server on your own network or VPN: type its IP address (`192.168.1.20`) instead of its name |
| *&lt;server&gt;'s HTTPS didn't work (&lt;reason&gt;), so nothing was sent. Whoever runs the server can check its HTTPS: &lt;link&gt;* | A server on your own network answered on its HTTPS port, but the encryption failed. The launcher never falls back to plain HTTP then, in case someone is in the way | Ask whoever runs the server to check its HTTPS. For a friend's server hosted from their launcher, use the [join code](Join-Codes) itself, not just the address |
| *&lt;server&gt; takes sign-ins over HTTPS only, and its HTTPS didn't work: &lt;reason&gt;* | The server sends sign-ins to HTTPS, which doesn't work from your PC | As above |
| *this server signs players in over HTTPS only* | The server refuses sign-ins over plain HTTP | Set the server up by its name, the way its host gave it to you, so HTTPS is used |
| *&lt;server&gt; answered &lt;status&gt;* / *&lt;server&gt;'s answer made no sense* | The server's status page gave an error or an answer the launcher couldn't read | Try again later. If it lasts, tell whoever runs the server |

### The Play screen

| Message | What it means | What to do |
|---|---|---|
| *The server didn't answer: &lt;reason&gt;* (in the bar at the bottom) | The server you're set up with isn't answering right now | Wait a few minutes and look again (the refresh button by the news). Check your internet connection. Still down? Switch servers in **Settings › Server** |
| *An older server: no player count or news.* | The server runs a version from before the launcher's status page | Nothing to do: you can play. Its host can update it |
| *This server doesn't share its news with the launcher.* | The same | Nothing to do |
| *Not set up: Play opens the setup.* | The game, server or account isn't set up yet (or the game's folder moved) | Press **Play** and go through the setup |
| *Set the game up first.* | Play was pressed with no game set up | Go through the setup |
| *Couldn't start &lt;exe&gt;: &lt;reason&gt;* | Windows couldn't start the game | Check the game is still in that folder (**Settings › Game**). Your antivirus may have blocked it: see [Antivirus Warnings](Antivirus-Warnings) |
| *Cross-Com's client was brought up to date. The game is starting.* | Not an error: the launcher carried a newer client and put it in first | Nothing to do |

### The launcher itself

| Message | What it means | What to do |
|---|---|---|
| *The launcher couldn't open its window: &lt;reason&gt; ... If this is a virtual machine, turn on its 3D acceleration or install its graphics driver, or start the launcher with CROSSCOM_RENDERER=software.* | The launcher's window needs OpenGL 2 or later, or its software drawing | Update your graphics driver. In a virtual machine, turn on 3D acceleration. Or set the environment variable `CROSSCOM_RENDERER` to `software` and start it again |
| *Not a link the launcher opens.* | A link in About wasn't one of the launcher's own | Report it: it shouldn't happen |

---

## Signing in and accounts

You have no password: your [identity](Your-Account-and-Identity) signs you in. The setup tries it on the server first; when it has no account there, the setup makes one with the name you choose. Many of these come after *Couldn't sign in with your identity:*.

| Message | What it means | What to do |
|---|---|---|
| *Enter a name: letters, digits, "-", "_" or ".".* | The name is empty, longer than 32 characters, or has a space or another character | Use 1 to 32 letters (A to Z), digits, `-`, `_` and `.` |
| *names are 1 to 32 letters, digits, '-', '_' or '.'* | The server refused the name for the same reason | As above |
| *that name is taken* | Another player on that server has it | Choose another name |
| *this identity has an account here already: &lt;name&gt;* | Your identity already has an account on that server, under that name | Run the setup again: it signs you in to `<name>` with nothing to type |
| *this server needs its sign-up code* | This server only lets players make accounts with a code its host gives out | Ask whoever runs it for the code, and type it in **Sign-up code** |
| *this server doesn't let players make accounts; ask whoever runs it* | Sign-up is turned off on that server | Ask its host to make your account, or to turn sign-up on |
| *the signature's time is off: check this PC's clock* | Your identity's signature carries the time, and your PC's clock is out by more than a few minutes | Windows: **Settings › Time & language › Date & time**, turn on *Set time automatically*, then **Sync now**. Try again |
| *the identity's signature doesn't match* / *signing in with this identity didn't work* | The server didn't accept your identity's signature for it | Check your PC's clock (above). Use the address exactly as the server's host gave it to you, and try again. Still failing? [Report it](Reporting-a-Problem), with the server's address |
| *too many failed sign-ins; try again later* | Several sign-ins failed from your address in a short time | Wait a few minutes, then try again |
| *too many sign-ups; try again later* | Many accounts were made from your address (or on the server) in a short time | Wait, then try again |
| *the server has had too many sign-ins from here; try again in a minute* | The server is limiting sign-ins from your address | Wait a minute |
| *couldn't make the account* / *couldn't check the account* / *couldn't make a game token* | Something went wrong on the server | Try again in a moment. If it lasts, tell whoever runs it |
| *the server refused (&lt;status&gt;)* / *the server's answer made no sense* | The server, or something in front of it, gave an answer the launcher didn't expect | Try again later; tell whoever runs it if it lasts |

### Your identity

These show in **Settings › Identity**.

| Message | What it means | What to do |
|---|---|---|
| *your identity (&lt;path&gt;) is encrypted for another Windows user or PC: use it again from where you copied it (Settings › Identity)* | `identity.key` was copied over as a file. It's encrypted for the Windows user that made it, so it can't be read anywhere else | On the old PC, use **Settings › Identity › Copy**, and on this one paste it into **Use an identity from another PC**, then **Use**. Don't copy the file itself |
| *couldn't read your identity (&lt;path&gt;): &lt;reason&gt;* / *couldn't save your identity (&lt;path&gt;): &lt;reason&gt;* | The file in `%APPDATA%\Cross-Com` couldn't be read or written | Check that folder isn't blocked by your antivirus or read-only. See [Files and Folders](Files-and-Folders) |
| *That isn't an identity copied from the Cross-Com launcher.* | The text pasted isn't an identity | Copy it again on the other PC with **Copy**, and paste all of it |
| *The identity is damaged.* | The pasted text is cut short or changed | Copy it again in full |
| *This replaces this PC's identity &lt;current&gt; with &lt;new&gt;: the accounts &lt;current&gt; has won't sign in from this PC any more. The launcher keeps &lt;current&gt; in its folder, so it can be put back.* | Not an error: it asks before replacing this PC's own identity | Confirm if that's what you want. The old one is kept as `identity.<short id>.key` |
| *... Couldn't sign in to &lt;server&gt; with it (&lt;reason&gt;); Setup tries again.* | The identity is in use, but signing in to your server with it failed just now | Run the setup again (**Settings › About › Run the setup again**) |
| *... It has no account on &lt;server&gt; yet: Setup makes one.* | The identity you're now using has no account on this server | Run the setup again to make one |

---

## Join codes and hosted servers

A [join code](Join-Codes) looks like `203.0.113.7#9a3f…` or `203.0.113.7:8080#9a3f…`: a server's address, sometimes a port, then `#` and its certificate's fingerprint (64 letters and digits). You paste it into **Another server** in the setup or **Settings › Server**, then press **Check**.

### Joining a friend's server

| Message | What it means | What to do |
|---|---|---|
| *That join code isn't whole: copy it again from the host's launcher (Host › Join code).* | The part after `#` isn't 64 hex digits: it was cut short when copied, or a character changed | Ask your friend to press **Copy** by the code on their **Host** screen and send it again. Paste it whole |
| *couldn't reach &lt;address&gt;: &lt;reason&gt;* | Nothing answered at that address | Check your friend's server is running (it runs only while their launcher is open). Check you used the right code: *Friends on the internet* if you aren't on their network or VPN. See [Troubleshooting](Troubleshooting#i-cant-join-my-friends-server-with-their-join-code) |
| *&lt;address&gt; didn't answer over HTTPS (&lt;reason&gt;). It may be down for now, or its host's join code may have changed.* | Their server didn't answer, or answered with another certificate than the code names | Try again in a moment. If it lasts, ask your friend for their current code |
| *... (not the certificate the join code names)* | Something answered at that address, but it isn't the server the code was made for: their server's certificate changed (they set it up afresh), or the address now reaches another machine | Ask your friend for their current join code |

### Hosting from the launcher (the Host screen)

For the problems behind these in depth, see [Hosting from the Launcher](Hosting-from-the-Launcher) and [Server Troubleshooting](Server-Troubleshooting).

| Message | What it means | What to do |
|---|---|---|
| *This launcher was built without the server: download a release.* | A development build without the server inside | Download the launcher from the [releases](https://github.com/JDevWebb/cross-com-enhanced/releases) |
| *Couldn't put the server in &lt;path&gt;: &lt;reason&gt;* | The launcher couldn't write `crosscom-server.exe` to `%APPDATA%\Cross-Com\Server` | Usually your antivirus: see [Antivirus Warnings](Antivirus-Warnings#the-hosted-server) |
| *Couldn't start the server: &lt;reason&gt;* | Windows wouldn't start it | As above; check the file is still there |
| *the server didn't answer on port 80* | It started, but its web side never answered: most likely another program has port 80 | Close the other program (a web server, some chat or remote-desktop tools), then **Start server** again |
| *... a port it needs (TCP 80, UDP 21030 or 21031) is in use by another program; close it and start again* | Another program holds one of the server's ports (perhaps another Cross-Com server) | Close it, then start again |
| *the server stopped (&lt;status&gt;)* / *the server stopped answering* | It ended by itself, or stopped answering. Its log's first error follows | Look at **Server log** on the Host screen, and [report it](Reporting-a-Problem) with `server.log` |
| *Start the server first.* | **Play on my server** was pressed before the server has ever started | Press **Start server** first |
| *Set the game up first: Play opens the setup.* | No game set up yet | Press **Play** and go through the setup, then come back |
| *Your game plays on your server now, as &lt;name&gt;.* | Not an error. Your game will sign in to your own server | Press **Play** when friends have joined. To go back, pick your server again in **Settings › Server** |

### The Host screen's "Reaching it" lines

| Line | What it means | What to do |
|---|---|---|
| **Windows Firewall · Not allowed**: *Windows wasn't allowed to let the server in: players on other PCs can't reach it. Stop and start again to be asked again.* | You answered **No** to Windows' prompt | **Stop server**, **Start server**, and answer **Yes** |
| **Windows Firewall · Couldn't change it**: *&lt;reason&gt;. Players on other PCs may not reach the server.* | The rules couldn't be added | Try again; [report it](Reporting-a-Problem) with the reason if it lasts |
| **Web port (TCP) · Forwarded**: *... Your router wouldn't give port 80 itself, so friends' games are sent to port &lt;port&gt; (the join code says it).* | Not an error: the router forwards another port (8080, say) to the server's port 80 | Nothing to do: the *Friends on the internet* code carries that port |
| *Your router didn't answer UPnP, PCP or NAT-PMP: turn UPnP on in its settings, or forward the port to this PC yourself.* | The router didn't answer any of the three ways of asking | Turn on UPnP in the router, then stop and start the server. The *Friends on the internet* code is made from the forward the router gives, so there's none without it: [Port Forwarding and Routers](Port-Forwarding-and-Routers) |
| *Your internet provider or another router is in front of yours (carrier-grade NAT): friends on the internet can't reach a server here. Friends on your network or a VPN such as Tailscale can.* | Your router has no public address of its own, so nothing from the internet reaches it | Host for **My network and VPN** and play over a VPN, ask your provider for a public address, or let a friend with a public address host |
| *Your router didn't forward it: &lt;reason&gt;* | The router refused | See [Port Forwarding and Routers](Port-Forwarding-and-Routers) |
| **Sign-in (UDP 21030)** / **Game services (UDP 21031) · Another port**: *Your router forwards &lt;address:port&gt; instead: friends' games need port &lt;port&gt; itself. Forward it to this PC in your router's settings.* | The router forwarded another port number, which the game can't use for these | Forward UDP 21030 and 21031 to this PC by hand in the router |
| **Internet · Not found**: *Your address on the internet couldn't be found: friends on your network or VPN can still play.* | Neither the router nor the community server could say your public address | There's no internet code. Use the network or VPN codes, or check your internet connection |
| **Internet · No join code**: *Your address on the internet is &lt;address&gt;. Your router didn't forward the web port, so there's no internet join code: forward a TCP port (8080, say) to this PC's port 80 in your router, then send friends &lt;address&gt;:8080 followed by the # and fingerprint of any code below.* | Your public address was found, but the router wouldn't forward the web port, so the launcher can't make the internet code | Forward a TCP port to this PC's port 80 in your router ([how](Port-Forwarding-and-Routers#forwarding-by-hand)), and write the code as the line says |
| **Relay (UDP 21032-21035) · Not forwarded** / **Some forwarded**: *Friends whose games can't reach each other (some mobile networks, Cloudflare WARP) play through these ports of your server; forward them to this PC to let them.* | The router didn't forward the relay's ports | Everyone else can still play. To let those friends in too, forward UDP 21032-21035 to this PC by hand: [Port Forwarding and Routers](Port-Forwarding-and-Routers) |
| **From outside · Reachable** | The community server reached your server's web port and both UDP ports: friends on the internet can join | Nothing to do |
| **From outside · Not reachable**: *The community server couldn't reach &lt;ports&gt; at &lt;address&gt;: friends on the internet can't join. ...* | Something stops traffic from the internet reaching those ports | Check the router forwards them to this PC, and that no other router is in front of it. See [Server Troubleshooting](Server-Troubleshooting) |
| **From outside · Another address**: *The internet sees this PC at &lt;address&gt;, not &lt;address&gt; as your router says: another router or your provider may be in front of yours.* | There's a second router, or your provider's NAT, in front of yours | As for carrier-grade NAT above |
| **From outside · Not checked** (*The community server couldn't check: &lt;reason&gt;.*, *couldn't be asked*, or *doesn't check hosted servers yet*) | The check from outside didn't happen. The reason may be *too many checks from here; try again in a minute*, or *only a public IPv4 address can be checked from outside* | Stop and start again in a minute, or ask a friend to try joining |

---

## The game and the client

### Overlay notes

Small notes in the top-right corner of the game.

| Note | What it means | What to do |
|---|---|---|
| *Cross-Com: F5 opens the overlay* (or your key) | The overlay is running | Nothing |
| *Cross-Com: signed in as &lt;name&gt;* | The game reached the server with your account | Nothing |
| *Server unreachable* | The overlay can't reach the server's status page | Usually brief (a restart). If it lasts, see [Troubleshooting](Troubleshooting#the-game-says-connection-to-server-lost-or-the-overlay-says-server-unreachable) |
| *&lt;n&gt; new news* | The server posted news | Open the overlay's **News** tab |
| *&lt;server&gt; is &lt;name&gt;, not this game's server* | The address reaches another game's server on the same machine | Set the server up by its own domain in the launcher |
| *Connection: Open. Anyone can join your matches* | Your game can be reached from outside | Nothing |
| *Connection: Moderate. Some players can't join your matches (overlay > Server)* | Most players can reach you; players behind strict routers can't | Turn on UPnP in your router. See [Your Connection](Your-Connection) |
| *Connection: your router forwards your game's port* | Playing on a server you host: your router forwards your game's port, so friends on the internet can join your matches. Your server can't check it from inside your network | Nothing; a friend joining is the test |
| *Connection: Strict. Few players can join your matches (overlay > Server)* | Your router changes the port for each player and doesn't forward the game's | Turn on UPnP in your router (often under *Advanced* or *NAT*). See [Your Connection](Your-Connection) |

### The overlay's tabs

| Message | What it means | What to do |
|---|---|---|
| *No server is set in crosscom.toml: the game looks for Ubisoft's servers, which are gone. Choose a server in the Cross-Com launcher.* | The client is installed, but the launcher's setup didn't finish | Quit the game and finish the setup in the launcher |
| *No account is set in crosscom.toml. Sign in with the Cross-Com launcher.* | The same, for the account | As above |
| *The server isn't answering: &lt;reason&gt;. The overlay asks again every minute.* | The server's status page didn't answer | Usually brief. If it lasts, check the server is up in the launcher |
| *The server answered, without its details (&lt;reason&gt;); it may be an older version.* | An older server | Nothing to do |
| *This address reaches &lt;name&gt;, not a Future Soldier server: the machine hosts both. ...* | As the note above | Set the server up by its own domain |
| *This server has no leaderboard yet (an older version).* | The server is older than the overlay's leaderboards | Nothing to do |
| *Nobody has played this mode yet. Players show here after their first match.* | Not an error | Play a match of that mode |
| *Only the lobby's host can change how many players it needs.* | You aren't the lobby's host | Ask the host |

### The game's own messages

| Message | What it means | What to do |
|---|---|---|
| *The host is using content that you have not yet downloaded* | The match uses a DLC pack you don't have | Join another match, or install the pack. Quick Match already leaves these out for you. See [DLC Packs](DLC-Packs) |
| *Entry Point Not Found* (`?Close@SavegameWriter@orbitclient@mg@@QAEX_N@Z could not be located`) | Launcher 0.1.0's client had this bug; 0.1.1 fixed it | Download the latest launcher and press **Play** |

### In crosscom.log

| Line | What it means | What to do |
|---|---|---|
| *DirectX 11 wouldn't make the device the overlay hooks through (&lt;reason&gt;)* | The overlay couldn't start on this PC's DirectX 11; the game runs without it | Try **Settings › Game › Renderer › DirectX 9**, update your graphics driver, and [report it](Reporting-a-Problem) |

---

## Updates

| Message | What it means | What to do |
|---|---|---|
| *Launcher &lt;version&gt; is available, with the client to match.* | Not an error: a new release | **Update**, or **What's new** to read about it first |
| *Launcher &lt;version&gt; is available: update once the game has closed.* | The game is running | Quit the game, then **Update** |
| *Version &lt;version&gt; is available: Update, in the bar above.* / *Up to date: &lt;version&gt; is the latest release.* | What **Check for updates** in About found | Nothing, or **Update** |
| *Couldn't look for a newer launcher: &lt;reason&gt;* | GitHub couldn't be reached | Check your internet connection; try later |
| *This is a development build: it doesn't update itself. ...* | Not a release build | Get the latest from the [releases](https://github.com/JDevWebb/cross-com-enhanced/releases) |
| *This launcher was built without the release key, so it can't check an update: ...* | A build that can't check updates' signatures | As above |
| *Couldn't update the launcher: release &lt;version&gt; isn't signed yet; try again later* | A release is being published and isn't signed yet | Try again in an hour or so |
| *Couldn't update the launcher: release &lt;version&gt; isn't signed by the project's release key as &lt;version&gt;; not installed* | The release's signature didn't check out, so nothing was installed | Don't install it by hand. [Report it](https://github.com/JDevWebb/cross-com-enhanced/security/advisories/new) privately: see [Reporting a Problem](Reporting-a-Problem#security-problems) |
| *Couldn't update the launcher: crosscom-launcher.exe doesn't match its published checksum; not installed* (or *SHA256SUMS doesn't list ...*, or *... changed after it was checked; not installed*) | The download wasn't the file that was signed | Try again. If it happens again, report it as above |
| *Couldn't update the launcher: couldn't download &lt;url&gt;: &lt;reason&gt;* / *the download from &lt;url&gt; stopped: &lt;reason&gt;* | The download failed | Check your connection, and try again |
| *Couldn't update the launcher: couldn't put the new launcher in place of &lt;path&gt;: &lt;reason&gt;* | The launcher couldn't replace its own file | Keep the launcher in a folder of your own (Desktop, Documents), not `Program Files`. Check your antivirus didn't take the new file: [Antivirus Warnings](Antivirus-Warnings) |
| *Couldn't update the launcher: the new launcher is in place, but didn't start (&lt;reason&gt;): start it again* | The update worked, but the new launcher didn't start | Start `crosscom-launcher.exe` again yourself |

---

## Connection and port forwarding

### Settings › Network › Test my connection

| Result | What it means | What to do |
|---|---|---|
| *Open: other players can reach your game directly.* | All good | Nothing |
| *Moderate: you can play with most players. Two players whose routers are both strict may not reach each other.* | Fine for most matches | Turning on UPnP helps |
| *Strict: your router gives each connection a different port, so many players won't be able to reach you. Turning on UPnP on your router fixes this.* | Players have trouble reaching you directly. A server with the [relay](Your-Connection#the-relay) carries your matches instead | Turn on UPnP in your router: [Port Forwarding and Routers](Port-Forwarding-and-Routers) |
| *Blocked: the game's traffic to the server didn't get through. A firewall, or the network you're on, may be blocking UDP.* | The server heard nothing from your PC | Check third-party firewalls; try another network (some school, work and public networks block games) |
| *Not tested: the server is on your own network or VPN, so there's nothing to test* | Your server is on your network: routers don't come into it | Nothing to do |
| *Not tested: the server is too old for the connection test* / *the server didn't say its ports (&lt;reason&gt;)* | The server can't run the test | Nothing to do; its host can update it |
| *Not tested: that's a server for &lt;game&gt;* | The address reaches another game's server | Set the server up by its own domain |
| *Not tested: &lt;server&gt; has no IPv4 address* / *couldn't look up &lt;server&gt;: &lt;reason&gt;* | The server's name couldn't be turned into an IPv4 address | Check your connection; the game needs IPv4 |

The test's details:

| Line | What it means |
|---|---|
| *The server: no answer to the game's traffic.* | As *Blocked* above |
| *Your router: changes the port for each player (a strict NAT).* | A strict router: see *Strict* above |
| *Your router: couldn't tell how it handles ports.* | The test couldn't find out |
| *Port forwarding: works (&lt;UPnP, PCP or NAT-PMP&gt;).* | All good |
| *Port forwarding: the router agreed (...), but nothing came in through it. Windows Firewall may not be letting the launcher in, or another router may be in front of it.* | The router said yes, but the server's packet didn't arrive. Answer **Yes** when Windows asks to add the launcher's rule, or there's a second router |
| *Port forwarding: the router agreed (...), but it wasn't checked: Windows Firewall wasn't allowed to let the test in (the game checks it itself when you play)* | You answered **No** to Windows' prompt. Run the test again and answer **Yes** |
| *Port forwarding: not available (your internet provider or another router is in front of yours).* | Carrier-grade NAT, or a second router: see [Your Connection](Your-Connection) |
| *Port forwarding: not available (the router didn't answer UPnP, PCP or NAT-PMP; it may be turned off in its settings).* | Turn UPnP on in the router |
| *Your router's internet address (&lt;a&gt;) isn't the one the server sees (&lt;b&gt;): you may be behind a second router or a VPN.* | A second router, your provider's NAT, or a VPN is in the way |

### Play screen checklist

| Line | What it means | What to do |
|---|---|---|
| **Firewall · Rules missing**: *Windows may stop other players reaching your game. Allow adds the rules (Windows asks first).* | The game's Windows Firewall rules aren't there | Press **Allow**, and **Yes** when Windows asks |
| **Port forwarding · Off**: *Turned off in Settings › Network.* | You turned it off | Turn it on in **Settings › Network**, unless you forward the port yourself |
| **Last game · Not checked yet** | No online game since setup | Play online once |
| **Last game · Moderate** / **Strict** | What the server found in your last game | As for the connection test above |

### Windows Firewall

| Message | What it means | What to do |
|---|---|---|
| *The game wasn't let through Windows Firewall: when Windows asks, the first time you play online, allow it.* | You answered **No** in the setup | Press **Allow** on the Play screen's Firewall line, or allow it when Windows asks. Windows' own prompt can minimise the fullscreen game, so **Allow** in the launcher is easier |
| *Windows Firewall wasn't changed: Windows asks again the first time you play online.* | You answered **No** to **Allow** | As above |
| *The game couldn't be let through Windows Firewall (&lt;reason&gt;): ...* / *Couldn't let the game through Windows Firewall: &lt;reason&gt;* | Adding the rules failed, for example *PowerShell ended with &lt;n&gt;: &lt;why&gt;* (the launcher tried PowerShell's firewall commands, then `netsh`, and both failed; *&lt;why&gt;* is Windows' words for each) or *couldn't ask Windows (error &lt;n&gt;)*. Older launchers say only *PowerShell ended with 1* | Try **Allow** again, with an up-to-date launcher. Some security software stops PowerShell and `netsh`; allow the game in that software instead, and send the message with a [report](Reporting-a-Problem) |
| *the launcher couldn't be let through Windows Firewall (&lt;reason&gt;)* | The connection test's own rule couldn't be added | The test still runs, but can't check port forwarding |

---

## Logs

These show in **Settings › Logs**, after a game, and when you press **Send now**.

| Message | What it means | What to do |
|---|---|---|
| *Logs sent: report &lt;id&gt;.* / *Logs of &lt;n&gt; games sent: report &lt;id&gt; the latest.* | They reached the server | Put the report id in your [issue](Reporting-a-Problem) |
| *No logs waiting to be sent.* | Every game's log has already gone | Nothing to do |
| *Logs wait until you've played online from this PC.* | The server only takes logs from a PC its account has played online from in the last day | Play online once; they go after that |
| *Logs aren't sent: turned off, or no server and account set up.* | **Send game logs after each game** is off, or the setup didn't finish | Turn it on, or attach the logs to your report yourself |
| *Logs not sent: &lt;reason&gt;. They'll go later.* | The server didn't take them this time, for example *the server doesn't take logs*, *too many logs from this account today; try again tomorrow* or *the log is too big: 4 MiB at most* | Nothing to do: they're kept in the game's `logs` folder. Attach them to your report if you need to |
| *Logs are being sent.* | A sending is already under way | Wait for it |
