# Your Connection

Whether other players can reach your game, how to test it, and what to do when they can't.

## Why it matters

Matches are hosted by the players, as they always were: when you host a lobby, the other players' games connect to yours. The server introduces you to each other and has both games open the way through your routers, which works for most home connections.

On top of that, while the game runs, Cross-Com's client asks your router to **forward the game's port** (UDP 2346) to your PC, so other players can reach you whatever their own router does. If a second copy of the game runs on the same PC (such as local split-screen or Nucleus Coop), it automatically moves to a free fallback port (UDP 2348–2355) and forwards that instead so the two instances don't collide. And players whose games can't reach each other at all play through the server's [relay](#the-relay).

## The four results

The launcher's connection test, the overlay and the Play screen all use the same words.

| Result | What it means | What to do |
|---|---|---|
| **Open** | Other players can reach your game directly. Any player can join the matches you host | Nothing |
| **Moderate** | You can play with most players. Two players whose routers are both strict may not reach each other, so players behind strict routers aren't sent to your lobbies | Turn on **UPnP** in your router to open it to everyone |
| **Forwarded** | Only for the host of a server [hosted from the launcher](Hosting-from-the-Launcher), playing on it: your router forwards your game's port, so players on the internet can join the matches you host. Your server, inside your network, can't check it from outside | Nothing; a friend joining is the test |
| **Strict** | Your router gives each connection a different port and doesn't forward the game's, so few players can reach you directly. On a server with the [relay](#the-relay) (the community network, and servers from 0.1.4), you play through it instead; on an older one, Quick Match only sends you to hosts anyone can reach | Turn on **UPnP** in your router (often under *Advanced* or *NAT*), then test again |
| **Blocked** | The game's traffic to the server didn't get through. A firewall, or the network you're on, may be blocking UDP | Check Windows Firewall and any other firewall; try another network |

## The connection test

**Settings › Network › Test my connection** (or **Test my connection ›** on the Play screen's status panel). It takes a few seconds, and tests from the server you've set up.

The test:

1. sends the game's kind of traffic to the server, to see whether it gets there and where the server sees you;
2. finds out how your router handles ports;
3. asks your router to forward the game's port (UDP 2346, or another one while the game is running and holds it), and has the server send a packet to it, to check that the forward really lets packets in;
4. shows what your last game found, if a game has been checked.

**It doesn't ask for permission first.** The server's packet comes in to the launcher, and a launcher Windows Firewall blocks gets nothing, so a rule for it can be needed. The test runs without one: if the packet comes in, there's nothing to add. Only when the router agreed to forward and the packet still didn't come in does the launcher say *The test's packet didn't come in*, and offer to add a rule for itself (incoming UDP only), then test again. Click **Yes** when Windows asks; with **No**, the result stays as it is. The setup usually adds this rule already; a launcher you've moved to another folder since doesn't have it. A server on your own network, and a router that doesn't answer, never ask.

**The test tells you about the launcher, not the game.** Windows Firewall's rules are for programs, not ports: a packet that reaches the launcher says the launcher is let in, and the game's `Future Soldier` exe has rules of its own. The game checks itself while you play, and the last line of the test shows that result (*Your last game: Open · 10 min ago…*). That line is the one to trust for the game.

### Reading the details

Under the result, a line for each part of the test:

| Line | What it tells you |
|---|---|
| **The server:** reached, and it sees you at *address* | Your traffic got to the server. *"no answer to the game's traffic"* means it didn't (**Blocked**) |
| **Your router:** keeps one port per connection | Good: other players can reach you through it |
| **Your router:** changes the port for each player (a strict NAT) | The reason for **Strict** |
| **Your router:** couldn't tell how it handles ports | The test couldn't find out |
| **Port forwarding:** works (*how*, on the game's port 2346) | The router forwarded the game's port, and the server's packet came in through it: **Open** |
| **Port forwarding:** works (*how*) | The same, on another port: the game was running and holds 2346, so the test used one of its own (the next line says so) |
| **Port forwarding:** the router agreed, but nothing came in through it | Windows Firewall may not be letting the launcher in (the launcher then offers to add its rule), another router may be in front of yours, or [your router doesn't deliver what it forwards](#the-router-agreed-but-nothing-came-in) |
| **Port forwarding:** the router agreed, but it wasn't checked | Usually because Windows Firewall wasn't allowed to let the test in |
| **Port forwarding:** not available (*why*) | The router didn't forward it. *"the router didn't answer UPnP, PCP or NAT-PMP; it may be turned off in its settings"*, or *"your internet provider or another router is in front of yours"* |
| **Your router's internet address (…) isn't the one the server sees (…)** | You may be behind a second router or a VPN |
| **The game is running and holds its own port (2346), so this test used another** | Nothing is wrong: the test only borrows the game's port when it's free. The game checks its own port while it runs (the next line, or Play's **Last game**) |
| **Your last game:** *Open · 10 min ago.* … | What the game itself found in its last game: the server reached it from the internet, or not. This one covers Windows Firewall for the game. Missing until a game has been checked |

When you [report a problem](Reporting-a-Problem) joining or hosting matches, include these lines.

### The router agreed, but nothing came in

The router said yes to the forward, and the server's packet didn't arrive. Check, in this order:

1. **Windows Firewall.** If the launcher offered to add its rule, say **Yes** and let it test again. For the game itself, see [The firewall](#the-firewall).
2. **Region blocking.** Some routers (UniFi's *Region Blocking*, for example) drop inbound traffic from chosen countries. They list a forward and still drop the server's packet when the server is in a blocked country, and they stop players from blocked countries reaching you directly. Allow the server's country, or put up with the relay for those players.
3. **Another router in front of yours**, or an internet provider that shares one address between customers ([carrier-grade NAT](#carrier-grade-nat)).
4. **The router's UPnP not working properly.** If the test says *the router refused (UPnP error 501, Action Failed)* for everything, UPnP is on but the router isn't acting on it. Save the UPnP setting again (or restart the router), then test again. A router with **Secure Mode** on accepted the launcher's requests in our tests.

## Port forwarding

**Settings › Network › Ask my router to forward the game's port** (on by default). While the game runs, the client:

- asks your router to forward the game's port, trying **UPnP**, then **PCP**, then **NAT-PMP**. It asks for the port the router already gives the game, so it never takes another PC's;
- checks once that the forward actually lets packets in;
- tells the server, which gives the forwarded port to the players in your matches, the same way it already gives them your internet address;
- renews the forward every 10 minutes. It ends half an hour after the game closes.

Nothing is forwarded for a server on your own network or VPN. `crosscom.log` in the game's folder says what happened (lines starting `port forward:`).

Turning the option off also stops the client's report about your router to the server (your PC's address on your home network, the forwarded port and how your router handles ports).

### Turning on UPnP in your router

Every router is different. Open your router's settings page (often `192.168.0.1` or `192.168.1.1`, or the address printed on the router), look under *Advanced*, *NAT*, *Network* or *Gaming* for **UPnP**, turn it on and save. Then close the game, start it again and run the test again.

More in [Port Forwarding and Routers](Port-Forwarding-and-Routers).

## The relay

Some connections can't be reached directly at all. **Cloudflare's WARP**, many **mobile networks** and some internet providers give every destination a port of its own, and two players on them can't join each other: the game says *"Failed to join friend. Unable to establish connection to host"*, or a party breaks up as its host starts a match. No router setting on the players' side fixes that.

For them, the server **relays** the match: their games send to the server, and it passes their traffic on to each other. There's nothing to set up, and it works with any Cross-Com client.

- **Who goes through it:** players whose connection gives each destination a port of its own (the server sees it as they sign in, also for several players behind one internet address), players on Cloudflare's WARP, and players whose client reports a strict connection, from their first lobby; and two players whose join just failed, or who already needed the relay, for the next two hours. Everyone else still plays directly.
- **It's chosen for each pair of players** (0.2.0). Only a pair that needs the relay is given it: in a match with one relayed player, the others still play each other directly. A direct player is never pulled into a relay because someone else needs one.
- **It starts from your next lobby.** The game learns where it can be reached as it opens Multiplayer. So **if a join fails, go back to the main menu, open Multiplayer again, and try once more**: the second time goes through the relay.
- **A relay near you** (0.2.0). A network can have **relay nodes**, small servers that only forward match traffic. The community test network has them in Seoul, Singapore, North America and Santiago: the server picks the node nearest to a player by their country (Europe, the Middle East, Africa and Central Asia use the main server in Germany). Two players on different nodes can play together. There's nothing to set up.
- **Expect more lag** than a direct match between players near each other: a relayed match goes by way of a node or the server.
- A server's host can put every player's matches through it, for a group whose direct connections mostly fail ([Server Settings](Server-Settings#the-relay)), and can add relay nodes ([Relay nodes](Server-Settings#relay-nodes)).

The relay can only help when you can reach the server itself. If your game signs in and then loses the server ("Connection to server lost"), something between you and the server is blocking its traffic: try another network, or a server closer to you.

## Carrier-grade NAT

If the test says your **internet provider or another router is in front of yours**, you're behind a *carrier-grade NAT* (CGNAT). It's common on mobile connections and on some fibre and satellite ones. Your router doesn't have a public internet address of its own, so no forward on it can help.

What you can do:

- Ask your provider for a **public IP address** (some call it a static or dedicated address). Many will give you one, sometimes for a fee.
- If you have two routers (say, your provider's box and your own router behind it), only the router your PC is connected to is asked for the forward; putting the provider's box in *bridge* or *modem* mode leaves just one.
- Otherwise you can still play: other players reach you directly when their routers allow it, and through [the relay](#the-relay) when they don't.

## The firewall

The game hosts matches itself, so Windows Firewall has to let other players in. The setup adds inbound rules for the game's two exes (UDP only), with one Windows permission prompt. Without them, Windows asks the first time you play online, and that prompt can minimise the fullscreen game.

The Play screen's **Firewall** line says **Game allowed**, **Not needed** or **Rules missing**. **Allow** adds the rules. The rules are named *Ghost Recon Future Soldier (Cross-Com)* and *Cross-Com launcher (connection test)* in Windows Defender Firewall's inbound rules.

**Not needed** means the server reached your game from the internet in your last game, so Windows is letting it in already (you allowed it when Windows asked, or another rule does). It isn't shown for a server hosted on your own PC, which can't check from outside: there the line stays **Rules missing** until the rules are added.

If **Allow** fails, the message says why (*Couldn't let the game through Windows Firewall: PowerShell ended with 1: …*). The launcher first adds the rules with PowerShell's firewall commands and, if those fail, with `netsh`; the message gives both reasons only when both fail. Send it with your [report](Reporting-a-Problem). Windows asks again the first time you play online, which can minimise the game: allow the game then.

## While you play

The overlay's **Server** tab shows **YOUR CONNECTION** for the game itself:

- **Others reach you**: Open, Moderate, Strict, Forwarded (playing on a server you host), or *Checking...* until the server has checked (once the game is in Multiplayer);
- **Port forward**: the forward your router made, such as `UPnP 203.0.113.7:2346`, or *none*;
- **Router**: how it handles ports (`consistent`, `symmetric` or `unknown`);
- and what to do if others can't reach you.

A note pops up in the corner when this changes, such as *"Connection: Moderate. Some players can't join your matches (overlay > Server)"*. The launcher's **Last game** line keeps what the last game found. See [The In-Game Overlay](The-In-Game-Overlay) and [The Launcher](The-Launcher#status).
