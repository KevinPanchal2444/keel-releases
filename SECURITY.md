<div align="center">

<img src="assets/keel.svg" width="64" alt="Keel logo">

# Security

[Reporting](#reporting-a-vulnerability) · [What Keel protects](#what-keel-protects) ·
[Checking a download](#checking-a-download) · [Updates](#updates) · [Code signing](#code-signing) ·
[Out of scope](#out-of-scope)

</div>

## Reporting a vulnerability

> [!CAUTION]
> Please **don't open a public issue** for a security problem.

[Report it privately](https://github.com/KevinPanchal2444/keel-releases/security/advisories/new) (this repository's
**Security** tab → **Report a vulnerability**). Only the maintainer sees it. Include:

- what you found, and the Keel version and OS you found it on
- how to reproduce it
- what you think an attacker could do with it

You'll get an acknowledgement, then a fix or a decision, as soon as possible. You're credited in the release notes
unless you ask not to be.

**Supported versions:** only the [latest release](https://github.com/KevinPanchal2444/keel-releases/releases/latest).
Fixes ship as a new version, which arrives in Keel if [updates](UPDATES.md) are on.

## What Keel protects

<table>
<tr>
<td width="50%" valign="top">

### 🔑 Your tokens

Kept only in your OS keychain. They reach git through a helper for each operation, and are never written to Keel's
database, git config, logs or command lines. Each token goes only to its own GitHub host, over HTTPS.

</td>
<td width="50%" valign="top">

### 👤 The right account

Keel refuses remotes it can't tie to one GitHub host, and logins git would use instead of the bound account. Before
each SSH push, it checks which account GitHub says the key signs in as, and stops if it's anyone else.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🗝️ Your SSH keys and config

Scanning for keys only reads, only when you ask, and never decrypts a key. Keel never changes your SSH config, never
deletes a private key, and refuses unknown host keys.

</td>
<td width="50%" valign="top">

### 📁 Repositories you open

Viewing a repository can't run its programs. Commits, pulls and pushes run its hooks, as git does, and each repo's
**Settings → Trust** lists them. Irreversible actions ask in a system dialog.

</td>
</tr>
</table>

## Checking a download

Each release has a `SHA256SUMS.txt`. [INSTALL.md](INSTALL.md#check-your-download) shows how to compare your file with
it.

A matching hash proves the file arrived intact, as it was uploaded. It doesn't prove who made it, because the list sits
on the same page as the file. Downloads are only as trustworthy as this page.

## Updates

Updates are checked with a public key built into Keel:

- Keel installs an update only if its signature matches that key. Anyone without the private key can't make one Keel
  accepts, even with access to this page.
- The signature names the version it was made for, so an older release can't be offered as a newer one.
- Checking is a plain download, without signing in, and sends nothing about you.

[UPDATES.md](UPDATES.md) explains how updates work.

## Code signing

| System | Today | What you see |
| --- | --- | --- |
| Windows | Not signed with a certificate | SmartScreen: **More info → Run anyway** |
| macOS | Signed without an Apple certificate (ad hoc), not notarized | **Privacy & Security → Open Anyway** |
| Linux | Packages aren't signed | Nothing; install as usual |

[INSTALL.md](INSTALL.md#2-install-and-open) walks through each warning. Updates are always signed, as described above.

## Out of scope

- Malware already running as your user. It can read your keychain the same way Keel does.
- Hooks in repositories you commit in. Treat an untrusted repository's hooks like any script you run.
- GitHub itself.

---

<p align="center"><a href="README.md">← Back to Keel</a></p>
