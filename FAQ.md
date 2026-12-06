# FAQ

**Jump to:** [The basics](#the-basics) · [Accounts](#accounts) · [Playing](#playing) · [Hosting and connections](#hosting-and-connections) · [Safety and privacy](#safety-and-privacy)

## The basics

### What is Cross-Com Enhanced?
Community servers for *Tom Clancy's Ghost Recon: Future Soldier* multiplayer on PC, which Ubisoft no longer runs, and a Windows launcher that sets the game up to use them. Every adversarial mode, Guerrilla and co-op work again. See [Home](Home) and [Getting Started](Getting-Started).

### Is it free?
Yes. The launcher, the server and the community test network are free. If you'd like to, you can chip in towards hosting the community test network (**Support on Ko-fi** in the launcher's About page). It's entirely optional, with no perks.

### Is it official?
No. It's a fan project, not affiliated with or endorsed by Ubisoft.

### Do I need my own copy of the game?
Yes. Cross-Com brings back the online services only, and ships no game files. You need *Ghost Recon: Future Soldier* for PC, and any DLC pack you want to play. We can't help you get them.

### Does it work with Steam and Ubisoft Connect copies?
Yes, both. The launcher finds the game where Steam and Ubisoft Connect install it, or you choose its folder (the one with `Future Soldier DX11.exe`). See [Getting Started](Getting-Started).

### Do I need Ubisoft Connect running, or a Ubisoft account?
No. The client stands in for Ubisoft's libraries in the game, so there's no Uplay or Ubisoft Connect sign-in. Your account is on the Cross-Com server.

### Does it work on Linux?
Every mode has been played end to end with Cross-Com under Wine on Linux, as well as on Windows. There's no Linux launcher: the launcher is a Windows program. If you try it, please [report](Reporting-a-Problem) how it went: the issue form has *Linux (Wine or Proton)*.

### Which modes work?
Every adversarial mode, ranked and player matches (Conflict, Decoy, Saboteur, Siege, and the DLC modes Stockade and Takeover), on every map; the campaign and Guerrilla in co-op; friends, parties, squads, Multiplayer Challenges, XP, unlocks, stats and leaderboards (in the [overlay](The-In-Game-Overlay)).

### Is voice chat working?
It hasn't been tested yet: it needs real microphones. It's on the test list, and reports are welcome.

### Can I play in a window?
No. The game runs fullscreen only: it has no windowed setting, and writes its fullscreen setting back each time it starts.

## Accounts

### What's my password?
There isn't one. The first time it runs, the launcher makes your **identity**, a key it keeps on your PC (encrypted for your Windows user). It signs you in on every server, so there's nothing to remember or type. See [Your Account and Identity](Your-Account-and-Identity).

### I forgot my password, or lost my account. Can it be reset?
There's no password to forget. Your account belongs to your identity: as long as you have it (on this PC, or a copy you kept), you can sign in. **Keep a copy somewhere safe**: **Settings › Identity › Copy**. Without the identity, the account can't be signed in to again.

### How do I play from another PC?
On this PC, **Settings › Identity › Copy**. On the other, paste it into **Use an identity from another PC** and press **Use**. Copying the `identity.key` file doesn't work. Keep the copied text private: whoever has it can sign in as you.

### Why doesn't the game ask for a profile name any more? Where did my campaign go?
Cross-Com gives each new account a game profile, named after the account, so the game doesn't ask. It's a copy of the profile you last played on this PC, so your options and campaign come along. To play another profile with your account, **Settings › Saves › Use for my account**.

### Can I keep my progress from another server?
Yes, once: start the game for that server, and in the launcher use **Settings › Saves › Bring my progress over**. See [Launcher Settings](Launcher-Settings#progress-from-another-server).

### Why were my account and stats reset?
The community test network runs test builds, and accounts and stats may be reset between builds. Don't get attached to your leaderboard rank yet.

## Playing

### DirectX 11 or DirectX 9?
DirectX 11, unless you have an older graphics card. Change it in **Settings › Game › Renderer**. See [Launcher Settings](Launcher-Settings).

### Do I need the DLC packs?
No: the base game is enough to play online. A match that uses a pack needs every player in it to have that pack, and Quick Match only finds you lobbies your game can load. See [DLC Packs](DLC-Packs).

### Why does a Quick Match start with only 2 players?
The game's own 8 is rarely reached on a small community's server, so Quick Matches start with 2 players or more by default. **Settings › Game › Fewest players to start a match** changes it (2 to 12), and a lobby's host can change it for that lobby in the overlay's **Lobby** tab.

### Can I play on a LAN?
Yes. Run a server on your network, or host one from the launcher's **Host** screen for **My network and VPN**, and everyone sets it up by its address on your network. A server there needs no HTTPS, and nothing is asked of your router. See [Hosting a Server](Hosting-a-Server) and [Hosting from the Launcher](Hosting-from-the-Launcher).

### Can I start the game from Steam or Ubisoft Connect?
Yes: the client is in the game's folder. But pressing **Play** in the launcher also brings the client up to date first, and puts it back if verifying the game's files took it out. When in doubt, use **Play**.

### How do I go back to the original game?
**Settings › Game › Restore the game's own files** takes Cross-Com out and puts back the two files it replaced. Your account and identity stay.

## Hosting and connections

### Can I host my own server?
Yes, two ways:
- **From the launcher:** its **Host** screen runs a server for your friends while the launcher is open, and gives you [join codes](Join-Codes) to share. See [Hosting from the Launcher](Hosting-from-the-Launcher).
- **A dedicated server:** on Linux with Docker, or on Windows, for a group that plays often. See [Hosting a Server](Hosting-a-Server).

### What's a join code?
A friend's server address with its certificate's fingerprint, like `203.0.113.7#9a3f…`. Paste it into **Settings › Server › Another server**, then **Check**: your launcher then talks to that server and no other. See [Join Codes](Join-Codes).

### Do I need to forward ports to play?
Usually not. While the game runs, the client asks your router to forward the game's port (UDP 2346) by UPnP, PCP or NAT-PMP, and the server helps players' games reach each other. Turning on UPnP in your router helps most. See [Your Connection](Your-Connection) and [Port Forwarding and Routers](Port-Forwarding-and-Routers).

### I'm on Cloudflare WARP or a mobile network, and can't join my friends
Those connections can't be reached directly, so the server **relays** your match. If a join fails, go back to the main menu, open Multiplayer again, and try once more: the second time goes through the relay. See [Your Connection](Your-Connection#the-relay).

### I can't get to Join Game the first time I open Multiplayer
Go back to the main menu and open Multiplayer again: Join Game can be selected the second time. See [Troubleshooting](Troubleshooting#join-game-cant-be-selected-when-i-open-multiplayer).

### Which ports does a server use?
UDP 21030 (sign-in), 21031 (everything else) and 21032 to 21047 ([the relay](Your-Connection#the-relay); 21032 to 21035 when hosted from the launcher), and TCP 80 for its web side (the online config, and the API). A server with HTTPS of its own (one hosted from the launcher, or set up with a join code) serves its HTTPS on that same port, and its port outside can be any your router gives; a server with HTTPS by a domain (Caddy) uses TCP 443 as well. See [Port Forwarding and Routers](Port-Forwarding-and-Routers) and [Server Settings](Server-Settings).

### Why does a server on the internet need HTTPS?
Signing in goes over HTTPS, so nobody on the way can read your game's sign-in token. The launcher only signs in to a server set up by name or by a public address over HTTPS. A server on your own network or VPN can do without. A server hosted from the launcher has HTTPS of its own, which its join code names.

## Safety and privacy

### Is it safe?
The code is open source, and each release is built by the repository's release workflow and signed with the project's release key; the launcher checks that signature on every update. Get it only from the [releases page](https://github.com/JDevWebb/cross-com-enhanced/releases), and check your first download: [Antivirus Warnings](Antivirus-Warnings#check-your-download-is-genuine).

### Why does Defender say it's a Trojan?
It's a false positive. The client replaces two of the game's libraries and hooks the game, as cheats do, and the files aren't code-signed yet. See [Antivirus Warnings](Antivirus-Warnings).

### Why does Windows ask to let PowerShell make changes?
That's the launcher adding Windows Firewall rules, so other players can reach your game: incoming UDP for the game and for the launcher's connection test (and, when you host, for the server). It changes nothing else. See [The Launcher](The-Launcher).

### What does it send, and to whom?
After each online game, its log goes to the server you played on, with your Windows user name and sign-in token taken out. While you play, the client tells the server about your router (your PC's address on your home network, the forwarded port), so players in your matches can reach you. The launcher asks GitHub for the latest release. Your identity never leaves your PC. **Settings › Logs** turns the logs off, and **Settings › Network** port forwarding. See [Launcher Settings](Launcher-Settings).

### Something's wrong. Where do I start?
[Troubleshooting](Troubleshooting), [Error Messages](Error-Messages), then [Reporting a Problem](Reporting-a-Problem).
