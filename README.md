<div align="center">

<img src="assets/keel.svg" width="96" alt="Keel logo">

# Keel

**Every repository pushes as the right GitHub account.**

A local-first desktop client for GitHub.<br>
No server of its own, no global git config to juggle, tokens kept in your OS keychain.

[![Latest release](https://img.shields.io/github/v/release/KevinPanchal2444/keel-releases?style=flat-square&label=latest&color=3B6FF0)](https://github.com/KevinPanchal2444/keel-releases/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/KevinPanchal2444/keel-releases/total?style=flat-square&color=1A3A9C)](https://github.com/KevinPanchal2444/keel-releases/releases)
![Status: early testing](https://img.shields.io/badge/status-early%20testing-888888?style=flat-square)
<br>
![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-111111?style=flat-square)
![macOS](https://img.shields.io/badge/macOS-11%2B-111111?style=flat-square&logo=apple&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-deb%20%7C%20rpm%20%7C%20AppImage-111111?style=flat-square&logo=linux&logoColor=white)

[**Download**](#download) · [**Why Keel**](#why-keel) · [**Install**](INSTALL.md) · [**Updates**](UPDATES.md) ·
[**Security**](SECURITY.md) · [**Report a problem**](#help-and-feedback)

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/screenshots/hero-dark.png">
  <img src="assets/screenshots/hero-light.png" width="100%"
       alt="Keel's Changes view: the repo, its branch and account in the top bar, two lines selected for staging in a diff">
</picture>

</div>

## Download

<div align="center">

[![Download the latest Keel](https://img.shields.io/badge/Download-latest%20release-3B6FF0?style=for-the-badge)](https://github.com/KevinPanchal2444/keel-releases/releases/latest)

</div>

Open the [latest release](https://github.com/KevinPanchal2444/keel-releases/releases/latest) and, under **Assets**,
download the one file for your computer:

| Your computer | File |
| --- | --- |
| **Windows** 10 or 11 | `Keel_<version>_x64-setup.exe`: installs for you, no admin rights needed |
| **Windows**, installed for every user | `Keel_<version>_x64_en-US.msi` |
| **Mac** with Apple Silicon (M1 or later) | `Keel_<version>_aarch64.dmg` |
| **Mac** with an Intel chip | `Keel_<version>_x64.dmg` |
| **Ubuntu**, Debian, Mint | `Keel_<version>_amd64.deb` |
| **Fedora**, openSUSE | `Keel-<version>-1.x86_64.rpm` |
| **Any other Linux** | `Keel_<version>_amd64.AppImage` |

Keel needs **Git 2.30 or newer**. Not sure which Mac you have? **Apple menu → About This Mac**: "Chip: Apple M…" means
Apple Silicon.

> [!NOTE]
> These are early builds, not yet signed by a certificate your OS knows, so it warns you the first time you open Keel.
> [INSTALL.md](INSTALL.md) shows how to get past that safely on each system, and how to check your download.

You can skip the `.sig`, `.tar.gz` and `latest.json` files. Keel uses them to update itself.

## Why Keel

<table>
<tr>
<td width="33%" valign="top">

### One repo, one account

Each repository is bound to an account and a commit identity. Keel commits as that identity and pushes with that
account's credentials, **per command**. Different repos push as different people at the same time, and switching a repo
to another account is one click.

</td>
<td width="33%" valign="top">

### Checked before it leaves

Before each network command, Keel checks where git will connect, and before each SSH push, which account the key signs
in as. Tokens never go to the wrong host. Connections Keel can't check are blocked, with the reason, and unknown SSH
host keys are refused.

</td>
<td width="33%" valign="top">

### Local-first

Keel talks to github.com, GHE.com or GitHub Enterprise Server directly. Tokens live in the OS keychain: never in git
config, the database, logs or command lines. Irreversible actions ask in a system dialog.

</td>
</tr>
</table>

<table>
<tr>
<td width="50%" valign="top">
<img src="assets/screenshots/push-preview.png" alt="The push preview: who pushes, to where, the commits, and what Keel checked">
<p align="center"><b>Push preview</b><br><sub>Who pushes, where to, the commits, and what Keel checked</sub></p>
</td>
<td width="50%" valign="top">
<img src="assets/screenshots/command-palette.png" alt="The command palette over the Changes view">
<p align="center"><b>Command palette</b><br><sub><kbd>Ctrl</kbd>/<kbd>⌘</kbd> <kbd>K</kbd>: repos, branches, pull requests, actions</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<img src="assets/screenshots/history.png" alt="History: commits not pushed yet, grouped above the remote's, with Undo">
<p align="center"><b>History</b><br><sub>What isn't pushed yet, file history, blame, and Undo</sub></p>
</td>
<td width="50%" valign="top">
<img src="assets/screenshots/pull-request.png" alt="A pull request: description, activity, reviewers, checks and the merge box">
<p align="center"><b>Pull requests</b><br><sub>Review, checks, and a merge pinned to the reviewed commit</sub></p>
</td>
</tr>
</table>

<p align="center"><sub>Screens from Keel's design, with sample data.</sub></p>

## What's inside

<details>
<summary><b>Accounts</b>: several GitHub accounts side by side</summary>

- Accounts on github.com, GHE.com and GitHub Enterprise Server, signed in through the browser or with a personal access
  token.
- Each account gets a colour, an SSH key (find one on this computer, or generate, add, test and replace one safely) and
  a transport: Auto, HTTPS or SSH.
- A repo is bound to an account automatically only when the choice is clear. Otherwise Keel asks.
- A repo's Settings say what plain git in a terminal would do differently, with the commands to fix it.

</details>

<details>
<summary><b>Local work</b>: stage lines, undo, history</summary>

- Stage by file, hunk or line. Commit, amend, and discard with Undo.
- Undo, reorder, squash, reword and drop commits that aren't pushed yet.
- **Undo** for Keel's last action in a repo: commit, merge, pull, cherry-pick, deleting a branch, and more.
- History with a commit graph, search, file history and blame. Branches, work trees, stashes, tags and submodules.
- A warning naming the files a merge would conflict in, and a part-by-part view to resolve them.

</details>

<details>
<summary><b>Sync</b>: push with a preview</summary>

- Fetch, pull, push, force-push with lease, clone, and publish a local repo to GitHub.
- The push preview shows the account, remote and commits, and warns about what the branch's GitHub rules would refuse.
- Files that look like secrets are named before they leave.

</details>

<details>
<summary><b>GitHub</b>: pull requests, Actions, issues</summary>

- Pull requests: create, review with line comments, merge, auto-merge, merge queue, and stacked pull requests.
- Actions: runs, logs, re-run, cancel, and running a workflow with its inputs.
- Issues, releases, notifications and **My work** across all your accounts.

</details>

<details>
<summary><b>Window</b>: themes, tray, keyboard</summary>

- System, light or dark theme, zoom and compact spacing. An optional tray icon.
- A command palette (<kbd>Ctrl</kbd>/<kbd>⌘</kbd> <kbd>K</kbd>) and shortcuts for everything. Press <kbd>?</kbd> to see them.
- Optional, signed updates: see [UPDATES.md](UPDATES.md).

</details>

## Install

[INSTALL.md](INSTALL.md) has the steps for each system:
[Windows](INSTALL.md#windows) · [macOS](INSTALL.md#macos) · [Linux](INSTALL.md#linux) ·
[checking a download](INSTALL.md#check-your-download) · [if something goes wrong](INSTALL.md#if-something-goes-wrong).

## Updates

Keel can keep itself up to date. On its first start it asks once whether to; **Settings → Updates** changes that at any
time. Updates come from this page, and Keel installs one only if its signature matches the key built into Keel.
[UPDATES.md](UPDATES.md) explains it all.

## Your data

Keel has no server. It talks only to GitHub (or your company's GitHub Enterprise), using the accounts you add, and to
this page when checking for updates. Tokens live in your OS keychain. Nothing is collected from you unless you send it.

## Help and feedback

<table>
<tr>
<td width="33%" valign="top">

### 🐞 Something broke

[Report a bug](https://github.com/KevinPanchal2444/keel-releases/issues/new?template=bug_report.yml) with your OS,
Keel's version and what happened.

</td>
<td width="33%" valign="top">

### 💡 An idea

[Suggest a feature](https://github.com/KevinPanchal2444/keel-releases/issues/new?template=feature_request.yml): what you
were trying to do, and what got in the way.

</td>
<td width="33%" valign="top">

### 🔒 A security problem

Please **don't** open an issue.
[Report it privately](https://github.com/KevinPanchal2444/keel-releases/security/advisories/new) instead.

</td>
</tr>
</table>

## Documents

| | |
| --- | --- |
| [Install](INSTALL.md) | downloading, checking and installing Keel on each system |
| [Updates](UPDATES.md) | how Keel updates itself, and how to turn it on or off |
| [Security](SECURITY.md) | what Keel protects, checking downloads, reporting a vulnerability |
| [Releases](https://github.com/KevinPanchal2444/keel-releases/releases) | every version and what changed in it |

## License

Keel is licensed under either of the [Apache License, Version 2.0](LICENSE-APACHE) or the [MIT license](LICENSE-MIT),
at your option.
