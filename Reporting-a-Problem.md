# Reporting a Problem

This is a test build, and **your reports are what it's for**. The fastest way to get a problem fixed:

1. **Send your logs from the launcher** right after it happens.
2. **Open an issue** that says what happened and roughly when, with your time zone.

Just have a question? Ask in [Discussions](https://github.com/JDevWebb/cross-com-enhanced/discussions/categories/help) instead. Found a security problem? Don't post it in public: see [Security problems](#security-problems).

**Jump to:** [Send your logs](#1-send-your-logs) · [Open an issue](#2-open-an-issue) · [Where the logs are](#where-the-logs-are) · [What's in a log, and what's removed](#whats-in-a-log-and-whats-removed) · [Security problems](#security-problems)

---

## 1. Send your logs

After each game you play online, the game's log from that run goes to the server you played on, so its host can see what went wrong. You don't have to do anything for that, unless you've turned it off. If PunkBuster, the game's anti-cheat, wrote its own logs during that run, the end of them goes with it, to show why it kicked someone: other players' internet addresses and PunkBuster IDs in them, and your CD key, are taken out first.

To send it straight away: **Settings › Logs**, then **Send now** beside **Last sent**. The launcher says how it went:

- *Logs sent: report &lt;id&gt;.* means it arrived. **Put that report id in your issue**: it's how the server's host finds your log.
- *Logs wait until you've played online from this PC.* The server only takes logs from a PC its account has played online from in the last day.
- *Logs aren't sent: turned off, or no server and account set up.* Turn on **Send game logs after each game**, or attach the logs yourself (below).

Other messages: [Error Messages › Logs](Error-Messages#logs).

For a problem between players (a join that failed, being dropped), **ask everyone involved to send theirs too**: the problem is found by putting the host's and the joiner's logs side by side with what the server saw.

Logs go to the server you played on. On a friend's server, or one you run, they go to that server's host, not to the project: attach them to the issue yourself.

---

## 2. Open an issue

[Open an issue](https://github.com/JDevWebb/cross-com-enhanced/issues/new/choose) and choose the form that fits. Each asks for what that kind of problem needs:

| Form | For |
|---|---|
| **Game or launcher problem** | The launcher (setup, settings, the DLC check), the overlay, signing in or making an account, progression, stats, friends and squads, crashes |
| **Can't join, host or stay connected** | Joins that fail or never finish, invites that never arrive, being dropped, Quick Match finding nobody, lag |
| **Running your own server** | A server you run: Docker, Caddy and HTTPS, accounts, news, players' logs |
| **Idea or improvement** | Something new, or something that could work better |
| **Game research** | Something you worked out about the game's protocols or data, in your own words |

Whatever the form, say:

1. **What you did and what happened,** and roughly when, with your time zone (or in UTC). Exact messages help most: a screenshot is fine. [Error Messages](Error-Messages) has the wording of most of them.
2. **The server** you played on, and your account name (and the others involved, if they don't mind being named).
3. **Your setup:** the launcher's version (its About page, or its title bar), Windows 10 or 11 or Linux (Wine or Proton), Ubisoft Connect or Steam, DirectX 11 or 9 (**Settings › Game › Renderer**).
4. **The logs:** that you sent them from the launcher and when (with the report id), or the files attached (see below).
5. **For a connection problem:** the details of **Settings › Network › Test my connection**, and anything unusual: a VPN, a mobile or satellite connection, two players behind one router, a router without UPnP, a firewall other than Windows'.

Before you send, look for an existing issue about the same thing, and add to it if there is one.

> [!NOTE]
> **Never attach the game's files,** or anything taken out of them, and please don't ask for them. Cross-Com doesn't provide the game or its DLC.

---

## Where the logs are

| Log | Where | What it has |
|---|---|---|
| `crosscom.log` | The game's folder, next to `Future Soldier DX11.exe` | The client's log of the current or last run of the game: signing in, the overlay, port forwarding |
| `logs\crosscom-<date-time>.log` | The game's folder, in `logs` | Earlier runs: the 20 newest, named by the time (UTC) each started. Those the server has taken end in `.sent.log` |
| `server.log` | `%APPDATA%\Cross-Com\Server` | The server you host from the launcher's **Host** screen (the Host screen shows its last lines under **Server log**) |

**Settings › Logs › Open logs folder** opens the game's `logs` folder. To open `%APPDATA%\Cross-Com\Server`, type that into File Explorer's address bar. More: [Files and Folders](Files-and-Folders).

A new `crosscom.log` begins each time the game starts, and the last one moves into `logs`. So after a problem, **send or copy the logs before you start the game again**, or find the right run in `logs` by its time.

`server.log` is written afresh each time you press **Start server**: copy it before you start the server again.

For a server you run with Docker or as a dedicated server, see [Server Troubleshooting](Server-Troubleshooting) for its logs.

---

## What's in a log, and what's removed

**Read a log before you paste it into an issue,** and take out anything you'd rather not share: it can contain your PC's name and your internet address. Issues are public.

When the launcher or the game **sends** a log to the server, your Windows user name (also as it appears in `C:\Users\<name>`) and the game's sign-in token are taken out first. Uploaded reports also record how the game exited (`exit_reason`) and include the end of the launcher's own log (with the same redactions). Only that server's host can read it, and it's kept for a limited time. Turning it off: [Launcher Settings](Launcher-Settings).

**Never post `crosscom.toml`** (in the game's folder) or anything from `%APPDATA%\Cross-Com`, such as `identity.key`: they hold your game's sign-in token and your identity. **Whoever has your identity can sign in as you.** Nobody working on the project will ever ask you for it. See [Your Account and Identity](Your-Account-and-Identity).

`server.log` has the names and addresses of the players on your server: cut what isn't needed, and hide addresses that aren't yours.

---

## Security problems

Found a weakness, such as a way to sign in as someone else, run code on a player's PC or a server, or read another player's data? Or a release whose signature doesn't check out? **Please don't open a public issue, discussion or pull request.**

Report it privately instead, on the repository's **Security** tab: **[Report a vulnerability](https://github.com/JDevWebb/cross-com-enhanced/security/advisories/new)**. Only the maintainer sees it. Helpful to include:

- what's affected (the launcher, the client DLLs, the server, or the community test network) and which version;
- the steps to reproduce it, and the smallest proof you can;
- what an attacker could do with it;
- whether you'd like credit, and under what name.

You'll hear back within 7 days. [SECURITY.md](https://github.com/JDevWebb/cross-com-enhanced/blob/main/SECURITY.md) says what's in scope, what happens next, and how to test the community servers in good faith.

Antivirus programs flagging the launcher aren't a security problem: see [Antivirus Warnings](Antivirus-Warnings).
