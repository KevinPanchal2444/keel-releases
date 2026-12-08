<div align="center">

<img src="assets/keel.svg" width="64" alt="Keel logo">

# How Keel updates itself

[Turning it on](#turning-it-on-or-off) · [What you see](#what-you-see) · [How it stays safe](#how-it-stays-safe) ·
[Older versions](#older-versions) · [Questions](#questions)

</div>

Keel can keep itself up to date from the [releases on this page](https://github.com/KevinPanchal2444/keel-releases/releases).
Nothing happens until you say so. Once you do, new versions download in the background, and Keel asks before it
restarts to install one.

## Turning it on or off

The first time Keel starts, it asks **Keep Keel up to date?**

- **Turn on** checks for new versions and downloads them by themselves.
- **Not now** leaves updates off. Keel doesn't ask again.

You can change this any time in **Settings → Updates**:

| Setting | What it does |
| --- | --- |
| **Check for updates** | Looks for a new version soon after Keel starts, then every hour. |
| **Download new versions automatically** | Downloads a new version as soon as it's found, so it's ready to install. |
| **Check now** | Looks right away. |

## What you see

```mermaid
%%{init: {'theme': 'neutral'}}%%
flowchart LR
  A["A new version<br/>is published"] --> B["Keel finds it<br/>within the hour"]
  B --> C["Downloads it<br/>in the background"]
  C --> D["Keel 0.1.4 is ready<br/>to install"]
  D -->|"Restart to update"| E["Keel restarts<br/>on the new version"]
```

1. A banner in the bottom-right corner of Keel says a new version is **available**, then **ready** once it has downloaded.
   If Keel is hidden or in the tray, a system notification tells you instead.
2. **What's new** shows that version's release notes, also in **Settings → Updates**.
3. **Restart to update** installs it and opens Keel again. Nothing installs until you choose this.

With automatic downloads off, the button says **Install and restart**, and Keel downloads the update when you click it.

> [!NOTE]
> On Linux, `.deb` and `.rpm` installs ask for your administrator password to install an update, the same as installing
> any package. The AppImage updates without asking.

## How it stays safe

- **Every update is signed.** Keel has a public key built into it, and installs an update only if its signature
  matches. A changed or corrupted download is refused.
- **The signature names the version.** An older release can't be passed off as a newer one.
- **Only published releases count.** Keel reads `latest.json` from the newest published release on this page. Drafts and
  pre-releases are ignored.
- **Nothing about you is sent.** Checking is a plain download from GitHub, without signing in. Keel sends no account,
  repository or usage information.

## Older versions

| You have | What to do |
| --- | --- |
| 0.1.0 | It can't update itself. Install the [latest release](https://github.com/KevinPanchal2444/keel-releases/releases/latest) by hand. |
| 0.1.1 or 0.1.2 | These look for updates in a place they can't reach, so they never find any. Install the [latest release](https://github.com/KevinPanchal2444/keel-releases/releases/latest) by hand once. |
| 0.1.3 or later | Updates arrive in Keel. |

Installing by hand over an older version keeps your accounts, repositories and settings.

## Questions

<details>
<summary><b>I turned updates on. Why haven't I seen a new version?</b></summary>

Keel checks soon after it starts and then every hour, so a new release can take up to an hour to show. Press
**Check now** in **Settings → Updates** to look right away. If it still says you're up to date, compare **Settings →
About** with the [latest release](https://github.com/KevinPanchal2444/keel-releases/releases/latest).

</details>

<details>
<summary><b>An update failed to install</b></summary>

Keel keeps the version you have and tells you why. Try **Check now** again. If it keeps failing, install the
[latest release](https://github.com/KevinPanchal2444/keel-releases/releases/latest) by hand, and
[report it](https://github.com/KevinPanchal2444/keel-releases/issues/new?template=bug_report.yml) with the message
Keel showed.

</details>

<details>
<summary><b>Settings says this copy of Keel can't update itself</b></summary>

Copies built from source, and 0.1.0, don't have the update key built in. Install the
[latest release](https://github.com/KevinPanchal2444/keel-releases/releases/latest) from this page.

</details>

---

<p align="center"><a href="README.md">← Back to Keel</a></p>
