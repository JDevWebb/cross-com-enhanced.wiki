# Getting Started

From a fresh download to your first online match: the launcher finds the game, installs Cross-Com's client, makes your account and starts the game.

## What you need

- **Tom Clancy's Ghost Recon: Future Soldier on PC**, your own copy, from **Ubisoft Connect** or **Steam**.
- **Windows 10 or 11** (Windows 7 and 8.1 start the launcher and the game's client since 0.2.0, but are untested: [tell us](Reporting-a-Problem) what you find), or **Linux** with the game under Wine or Proton: see [Playing on Linux](Playing-on-Linux).
- Nothing else to install: the launcher is a single native Windows program, with no WebView2 or other runtime.

> [!NOTE]
> Cross-Com brings back the online services only. It doesn't provide the game or its DLC, and can't help you get them. The base game is enough to play online; see [DLC Packs](DLC-Packs) for what the packs add.

## 1. Download the launcher

Download **`crosscom-launcher.exe`** from the [latest release](https://github.com/JDevWebb/cross-com-enhanced/releases).

It's one file. Keep it in a folder of your own, such as your Desktop or Documents, **not Program Files**, so it can update itself.

> [!WARNING]
> Microsoft Defender removes the launcher as soon as it's downloaded, calling it `Trojan:Win32/Bearfoos.B!ml`. That's a false positive: the files aren't code-signed yet, and the client hooks the game the way cheats do. [Antivirus Warnings](Antivirus-Warnings) says how to check the download and get it back.

## 2. Run it: the setup

The first time it runs, the launcher shows its setup, a step at a time: **The game**, **The server**, **Your name**, **Game options** and **Set up**. Nothing is changed until you press **Set up** on the last step. **Back** goes to an earlier step, and you can also click a step you've already done in the bar at the top.

While the setup shows, **Play** and **News** in the side menu are locked. **Host** and **Settings** still open.

<img src="https://raw.githubusercontent.com/JDevWebb/cross-com-enhanced/main/docs/screenshots/launcher-setup.png" width="720" alt="The launcher's setup at its account step: the game folder found and the community test network answering, then a name for a new account and the server's sign-up code, with no password">

### Step 1: The game

The launcher looks for the game where Ubisoft Connect and Steam install it, and shows the folder it found. Below it, it lists the three [DLC packs](DLC-Packs) and whether each is installed.

If it says *"Not found where Ubisoft Connect or Steam install it"*, press **Choose folder** and pick the folder that holds `Future Soldier DX11.exe`. Found the wrong copy? **Choose another folder**.

### Step 2: The server

The **Community test network** (`grfs-test.jdevwebb.net`) is already chosen. It's open to everyone testing Cross-Com, so every Quick Match search finds the other testers. Accounts and stats on it may be reset between test builds.

To play somewhere else, choose **Another server** and type its address in **The server's address** (for example `play.example.org` or `192.168.1.20`), then press **Check**. See [Joining a friend's server](#joining-a-friends-server) below for join codes.

The launcher asks the server before you can go on. When it answers you'll see *"It answered: the game will sign in at …"*.

### Step 3: Your name

There's **no password**. The launcher makes an [identity](Your-Account-and-Identity) for you, a key kept on this PC, and that signs you in.

- If your identity already has an account on this server, you'll see **Signed in as** your name, with nothing to type.
- Otherwise, choose the **Name** other players will see. It can use letters, digits, `-`, `_` and `.`, up to 32 characters.
- **Sign-up code** *(if the server has one)*: some servers only let in players their host gave a code to. The community test network doesn't need one.

### Step 4: Game options

Each one is already set as recommended, and all of them are in [Settings](Launcher-Settings) later.

| Option | Default | What it does |
|---|---|---|
| **Skip the intro videos** | On | Straight to the main menu |
| **Use DirectX 9** | Off | Only for older graphics cards; DirectX 11 otherwise |
| **In-game overlay** | On | The server, your connection and who's online, over the game ([The In-Game Overlay](The-In-Game-Overlay)) |
| **Ask my router to forward the game's port** | On | UPnP, PCP or NAT-PMP while the game runs, so other players reach you directly ([Your Connection](Your-Connection)) |
| **Send game logs after each game** | On | Helps fix problems. Your Windows user name and sign-in token are removed |

### Step 5: Set up

The last step sums up what you chose. Pressing **Set up**:

1. installs Cross-Com's client into the game, keeping the game's own files so you can put them back any time ([Files and Folders](Files-and-Folders#undoing-the-install));
2. makes your account on the server (or signs you in to the one your identity already has there);
3. saves your settings;
4. lets the game through Windows Firewall.

If the firewall rules aren't there yet, the step says **Windows will ask for permission**. When you press Set up, Windows asks whether to let *Windows PowerShell* make changes to your PC: that's the launcher adding Windows Firewall rules, for the game and for the launcher's connection test, and nothing else. Click **Yes**. With **No**, the setup still finishes, but Windows asks again the first time you play online, which can minimise the game.

## 3. Press Play

You're on the [Play screen](The-Launcher#the-play-screen). Press **PLAY**. The game starts on the server you set up, already signed in.

In the game, press <kbd>F5</kbd> for the [overlay](The-In-Game-Overlay) (<kbd>Fn</kbd>+<kbd>F5</kbd> on most laptops, or choose another key in **Settings › Game › Overlay key**). <kbd>F5</kbd> or <kbd>Esc</kbd> closes it.

The game runs fullscreen only: it has no windowed setting.

## Joining a friend's server

A friend who [hosts a server from their launcher](Hosting-from-the-Launcher) gives you a **join code**: their server's address with its certificate's fingerprint, such as `203.0.113.24:8080#5c1e…`. To use it:

1. On the setup's **The server** step, choose **Another server**. (Already set up? Go to **Settings › Server** instead.)
2. Paste the whole join code into **The server's address**.
3. Press **Check**, then carry on. In Settings, press **Switch to this server**.

Your identity makes you an account there too; you choose its name the same way. A server with a domain of its own is joined by its name, such as `play.example.org`, and one on your network without HTTPS by its address; any other server gives you a join code. More in [Join Codes](Join-Codes).

## What next

- [The Launcher](The-Launcher): the Play screen and its status panel.
- [Your Connection](Your-Connection): test how reachable you are, so others can join your matches.
- [Your Account and Identity](Your-Account-and-Identity): playing from another PC, and backing up your identity.
- [Hosting from the Launcher](Hosting-from-the-Launcher): run a server for your friends.
- Something wrong? [Troubleshooting](Troubleshooting) and [Reporting a Problem](Reporting-a-Problem).

The setup only shows the first time. **Settings › About › Run the setup again** goes through it once more, and changes nothing until its last step.
