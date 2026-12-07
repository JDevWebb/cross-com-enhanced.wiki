# Antivirus Warnings

**Microsoft Defender removes `crosscom-launcher.exe` as soon as it's downloaded**, calling it `Trojan:Win32/Bearfoos.B!ml`. Other antivirus programs may flag the launcher, the client DLLs it installs into the game, or the server it runs when you host. **These are false positives.** This page says why it happens, how to check your download is genuine, and how to get the files back.

**Jump to:** [Why it happens](#why-it-happens) · [Check your download is genuine](#check-your-download-is-genuine) · [Get it back from quarantine](#get-it-back-from-quarantine) · [Add exclusions](#add-exclusions) · [The hosted server](#the-hosted-server) · [Other antivirus programs](#other-antivirus-programs)

---

## Why it happens

- **The client works the way cheats do.** It replaces two of the game's libraries (`uplay_r1_loader.dll` and `ubiorbitapi_r2_loader.dll`) and hooks the game, so it signs in to a Cross-Com server instead of Ubisoft's and can draw the overlay. The launcher carries those DLLs and installs them.
- **The files aren't code-signed for Windows yet,** and they're new, so Windows has no reputation for them.
- **`uplay_r1_loader.dll` gets the most flags on VirusTotal** (15 of 73 engines for 0.1.12; the launcher, the server and the other DLL get 0 to 2). It's a small library that only loads the real one and passes calls on: it doesn't touch the network or the registry, start other programs or write into other processes. These are generic or machine-learning detections of that pattern, and the counts change as engines update.

A name ending in `!ml` is a machine-learning guess, not a match with known malware.

Every release is built by the repository's release workflow, and signed with the project's release key. Each release's notes link every file's [VirusTotal](https://www.virustotal.com) results.

---

## Check your download is genuine

Get the launcher **only from the [releases page](https://github.com/JDevWebb/cross-com-enhanced/releases)**: not from a mirror, a Discord upload or a video description. Then check it before you first run it. After that, the launcher checks the signature of every update itself.

**Check the signature, not only the hash.** A file's hash matching `SHA256SUMS` only shows it wasn't damaged on the way: `SHA256SUMS` is on the same page as the files, so whoever could swap a file could swap its line too. The release key's signature is what shows the release is the project's.

Every release has, next to its files:

| File | What it is |
|---|---|
| `SHA256SUMS` | Each file's SHA-256 |
| `SHA256SUMS.sig` | The release key's signature of the version and `SHA256SUMS` |
| `IMAGE`, `IMAGE.sig` | The server's Docker image, and its signature |
| `THIRD-PARTY-NOTICES.txt` | The libraries the files are built with, and their licences |

### On Windows, with Git Bash

`verify-release.sh` checks the signature and every file at once. It needs bash and OpenSSL 3, which **Git Bash** has: it comes with [Git for Windows](https://git-scm.com/download/win).

1. **Put the downloads in one folder:** `crosscom-launcher.exe`, `SHA256SUMS` and `SHA256SUMS.sig`, from the same release.
2. **Open Git Bash in that folder** (right-click in the folder › *Open Git Bash here*, or `cd` to it).
3. **Download the script from the release's own tag** (not from `main`, and not a copy someone sent you). With the release's version in place of `0.1.3`, both times:
   ```sh
   curl -fsSLO https://raw.githubusercontent.com/JDevWebb/cross-com-enhanced/v0.1.3/scripts/verify-release.sh
   ```
4. **Run it, with the version:**
   ```sh
   bash verify-release.sh 0.1.3
   ```
   It must end with `verify-release: N file(s) of 0.1.3 check out.` Anything else: don't run the files.
5. **Compare the fingerprint it prints** with the one the maintainer publishes on [their GitHub profile](https://github.com/JDevWebb), outside the repository, and with the one in [docs/releasing.md](https://github.com/JDevWebb/cross-com-enhanced/blob/main/docs/releasing.md#the-release-key). The script and the key come from the same repository as the release; the fingerprint published elsewhere shows they weren't swapped together. If the two ever differ, don't trust either, and [report it privately](Reporting-a-Problem#security-problems).

On Linux or macOS, the same steps work in a terminal (macOS needs OpenSSL 3, not its own LibreSSL).

### Optional: where it was built

With the [GitHub CLI](https://cli.github.com), this shows a file was built by the repository's release workflow, from the release's tag (the release's version in both places):

```sh
gh attestation verify crosscom-launcher.exe --repo JDevWebb/cross-com-enhanced \
  --source-ref refs/tags/v0.1.3 \
  --signer-workflow JDevWebb/cross-com-enhanced/.github/workflows/release.yml
```

More, including checking the server's image: [docs/releasing.md › Checking a download](https://github.com/JDevWebb/cross-com-enhanced/blob/main/docs/releasing.md#checking-a-download).

### "Windows protected your PC"

Windows SmartScreen may show this when you run `crosscom-launcher.exe`, because the file is new and unsigned. Once you've checked the download, choose **More info › Run anyway**.

---

## Get it back from quarantine

You'll notice: `crosscom-launcher.exe` vanishes after downloading or updating, the Play screen's **Client** line says **Not installed** after you'd set it up, or the game stops signing in to Cross-Com.

1. Open **Windows Security › Virus & threat protection › Protection history**.
2. Open the entry for the file (`crosscom-launcher.exe`, a client DLL, or `crosscom-server.exe`).
3. Choose **Actions › Restore** (or **Allow on device**). Defender then leaves that file alone.
4. If it was a client DLL, press **Play** in the launcher: it installs the client again before the game starts.

Then add the exclusions below, so updates aren't taken next time.

---

## Add exclusions

So updates, the game's files and the hosted server aren't removed later, exclude just these folders:

| Folder | What's in it |
|---|---|
| The launcher's folder (where you keep `crosscom-launcher.exe`) | The launcher, and its updates |
| The game's folder (the one with `Future Soldier DX11.exe`; **Settings › Game** shows it) | The client DLLs the launcher installs |
| `%APPDATA%\Cross-Com\Server` | The server, when you host from the launcher (see [below](#the-hosted-server)) |

In **Windows Security › Virus & threat protection › Manage settings › Exclusions › Add or remove exclusions › Add an exclusion › Folder**, add each one.

Or in PowerShell run as administrator, with your own paths:

```powershell
Add-MpPreference -ExclusionPath "C:\Users\You\Documents\Cross-Com"
Add-MpPreference -ExclusionPath "C:\Program Files (x86)\Steam\steamapps\common\Ghost Recon Future Soldier"
Add-MpPreference -ExclusionPath "$env:APPDATA\Cross-Com\Server"
```

**Don't turn your antivirus off.** The exclusions are all it needs. Which files go where: [Files and Folders](Files-and-Folders).

---

## The hosted server

When you host from the launcher's **Host** screen, the launcher writes the server it carries to `%APPDATA%\Cross-Com\Server\crosscom-server.exe` and runs it from there, hidden, while the launcher is open. Antivirus programs may flag that file too, for the same reasons.

Signs of it: **Start server** fails with *Couldn't put the server in …* or *Couldn't start the server: …*, or the server stops by itself as soon as it starts.

1. Restore `crosscom-server.exe` from quarantine, as [above](#get-it-back-from-quarantine).
2. Exclude `%APPDATA%\Cross-Com\Server`, as [above](#add-exclusions).
3. Press **Start server** again. The launcher writes the file again whenever it's missing or different from the one it carries.

More on hosting: [Hosting from the Launcher](Hosting-from-the-Launcher).

---

## Other antivirus programs

The idea is the same in every program: restore the file from its quarantine, and add the folders above as exclusions (sometimes called *exceptions* or *trusted folders*).

Reporting the false positive to your antivirus helps clear it for everyone, usually within days. For Defender: [Microsoft's file submission page](https://www.microsoft.com/wdsi/filesubmission). Other vendors have their own form on their web site.
