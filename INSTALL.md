<div align="center">

<img src="assets/keel.svg" width="64" alt="Keel logo">

# Installing Keel

[Download](#1-download-the-right-file) · [Check](#check-your-download) · [Windows](#windows) · [macOS](#macos) ·
[Linux](#linux) · [Before you start](#before-you-start) · [Problems](#if-something-goes-wrong)

</div>

These are early builds. They aren't signed with a certificate your OS already trusts yet, so the first time you open
Keel, your OS warns you. The steps below get past that warning safely, once per version.

## 1. Download the right file

Open the [latest release](https://github.com/KevinPanchal2444/keel-releases/releases/latest) and download one file
from **Assets**:

| Your computer | File to download |
| --- | --- |
| Windows 10 or 11 | `Keel_<version>_x64-setup.exe` |
| Windows, for every user of the computer (needs admin rights) | `Keel_<version>_x64_en-US.msi` |
| Mac with Apple Silicon (M1 or later) | `Keel_<version>_aarch64.dmg` |
| Mac with an Intel chip | `Keel_<version>_x64.dmg` |
| Ubuntu, Debian, Mint | `Keel_<version>_amd64.deb` (or the `.AppImage`) |
| Fedora, openSUSE | `Keel-<version>-1.x86_64.rpm` (or the `.AppImage`) |
| Any other Linux | `Keel_<version>_amd64.AppImage` |

> [!TIP]
> Not sure which Mac you have? **Apple menu → About This Mac**. "Chip: Apple M…" means Apple Silicon.

## Check your download

Optional, and recommended. Each release has a `SHA256SUMS.txt` with one line per file. Work out your file's hash and
compare it with the line for that file:

<table>
<tr><th>Windows (PowerShell)</th><th>macOS and Linux</th></tr>
<tr>
<td>

```powershell
Get-FileHash .\Keel_0.1.3_x64-setup.exe
```

</td>
<td>

```sh
shasum -a 256 Keel_0.1.3_aarch64.dmg
```

</td>
</tr>
</table>

Use your file's real name. If the hashes don't match, don't open the file: download it again, and
[report it](https://github.com/KevinPanchal2444/keel-releases/issues/new?template=bug_report.yml) if it still doesn't
match. The hash proves the file arrived intact. [SECURITY.md](SECURITY.md#checking-a-download) says what it doesn't
prove.

## 2. Install and open

### Windows

1. Run `Keel_<version>_x64-setup.exe`.
2. If **Windows protected your PC** appears, click **More info**, then **Run anyway**.
3. Keel installs for your user only, without admin rights, and opens.

WebView2 comes with Windows 10 and 11. If it's missing, the installer downloads it.

### macOS

1. Open the `.dmg` and drag **Keel** into **Applications**.
2. Open Keel from Applications. macOS says it can't verify the developer. Click **Done**, not Move to Trash.
3. Open **System Settings → Privacy & Security**, scroll down to **Security**, and click **Open Anyway** next to Keel.
4. Confirm with your password or Touch ID.

> [!IMPORTANT]
> On macOS 15 (Sequoia) and later, Control-click → Open no longer skips this check. Step 3 is the only way.

### Linux

| Package | Install |
| --- | --- |
| Debian, Ubuntu, Mint | `sudo apt install ./Keel_<version>_amd64.deb` |
| Fedora, openSUSE | `sudo dnf install ./Keel-<version>-1.x86_64.rpm` |
| AppImage | `chmod +x Keel_*.AppImage`, then `./Keel_*.AppImage` |

- The `.deb` and `.rpm` install git with Keel if it's missing.
- Keel keeps sign-in tokens in your desktop keyring. **GNOME Keyring or KWallet must be running**, or Keel won't
  remember your sign-in after a restart.
- On GNOME, the tray icon needs the AppIndicator extension. Without it, open Keel again to show its window.

## Before you start

- **Git 2.30 or newer.** Git for Windows on Windows, the Xcode Command Line Tools on macOS (`xcode-select --install`),
  or your distribution's `git` package. Git from Homebrew or MacPorts is found too. If git is missing, Keel says so
  and offers **Try again** once you've installed it.
- **Try it on test repositories first.** Keel can push, merge and delete branches, and these are early builds.
- **Turn on updates** when Keel asks, so fixes arrive by themselves. See [UPDATES.md](UPDATES.md).

## If something goes wrong

<details>
<summary><b>Keel's window stays blank or white on Linux</b></summary>

Some NVIDIA drivers and Wayland setups need this. Start Keel with:

```sh
WEBKIT_DISABLE_DMABUF_RENDERER=1 keel
```

For the AppImage, put the same variable before `./Keel_*.AppImage`. Please
[report it](https://github.com/KevinPanchal2444/keel-releases/issues/new?template=bug_report.yml) with your GPU and
desktop.

</details>

<details>
<summary><b>macOS says Keel "is damaged and can't be opened"</b></summary>

Download the `.dmg` again from the [latest release](https://github.com/KevinPanchal2444/keel-releases/releases/latest),
and make sure it matches your Mac: `aarch64` for Apple Silicon, `x64` for Intel. Then follow the [macOS](#macos)
steps.

</details>

<details>
<summary><b>Keel forgets my sign-in after a restart on Linux</b></summary>

Your desktop keyring isn't running. Install and start GNOME Keyring or KWallet, then sign in again.

</details>

<details>
<summary><b>Keel says it couldn't start</b></summary>

The message gives the reason. Most often git is missing or older than 2.30: install it, then press **Try again**.

</details>

## Removing Keel

| System | How |
| --- | --- |
| Windows | **Settings → Apps → Installed apps → Keel → Uninstall** |
| macOS | Drag **Keel** from Applications to the Trash |
| Debian, Ubuntu, Mint | `sudo apt remove keel` |
| Fedora, openSUSE | `sudo dnf remove keel` |
| AppImage | Delete the file |

Before removing Keel, remove your accounts in Keel if you want their tokens gone from your keychain too.

---

<p align="center"><a href="README.md">← Back to Keel</a></p>
